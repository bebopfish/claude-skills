---
name: run-issues
description: Execute issues produced by the /to-issues skill by building a dependency DAG and dispatching AFK issues to parallel sub-agents (each in its own git worktree). Use this whenever the user says "run the issues", "execute the issues", "跑一下这些 issue", "并行执行 issues", "let agents work on the issues", "kick off the issue queue", or asks to start working on multiple issues that to-issues just generated — even if they don't mention parallelism explicitly. Also use when the user wants to know what can be parallelized given a set of issues.
---

# Run Issues

Execute a batch of issues that `to-issues` wrote out — figure out which can run in parallel, dispatch a sub-agent per issue inside an isolated git worktree, then summarize the resulting commits for the user.

## Where issues live

The Matt Pocock skill family (which `to-issues` belongs to) is configured per-repo by `/setup-matt-pocock-skills`. That setup writes `docs/agents/issue-tracker.md`, which is the source of truth for where and how issues are stored. **Read that file first** before guessing — it tells you whether this repo uses GitHub, GitLab, or local markdown, and (for local) the directory layout.

Discovery order:

1. **Path the user passed as argument** (`/run-issues .scratch/auth/issues/`, a feature-slug like `/run-issues auth`, or a glob).
2. **`docs/agents/issue-tracker.md`** — read it and follow whatever convention it documents. The default Matt Pocock local-tracker layout is:
   - One feature per directory: `.scratch/<feature-slug>/`
   - PRD at `.scratch/<feature-slug>/PRD.md`
   - Issues at `.scratch/<feature-slug>/issues/<NN>-<slug>.md` (two-digit, reset per feature)
   - Triage state on a `Status:` line near the top of each issue
3. **Common fallbacks** if neither of the above resolves: `.scratch/*/issues/`, then any single `./issues/` or `./docs/issues/` directory. If multiple feature directories exist under `.scratch/`, ask the user which feature to run rather than scanning all of them — running unrelated features in one go is almost never what's wanted.
4. Ask the user for the path.

Each issue file follows the `to-issues` template — `## What to build`, `## Acceptance criteria`, `## Blocked by`, plus a `Status:` line near the top. There may also be a `## Comments` section at the bottom that holds the conversation history; ignore it for execution but preserve it (sub-agents may append progress there).

**PRD context**: If a sibling `PRD.md` exists in the feature directory, read it once — it's the parent spec the issues were sliced out of. Include it in each sub-agent's prompt as background. It explains *why* the slices look the way they do, which often matters when the sub-agent has to make small judgment calls.

## The flow

### 1. Load and parse issues

Read every issue file. For each one extract:

- **id** — usually the filename stem (e.g. `02-add-login.md` → `02`). If the first heading has an explicit id, use that.
- **title** — first `# ` heading or filename.
- **status** — parse the `Status:` line. Canonical Matt Pocock values from `docs/agents/triage-labels.md`:
  - `ready-for-agent` → runnable by a sub-agent (this is the AFK equivalent)
  - `ready-for-human` → needs a human (this is the HITL equivalent — skip by default)
  - `needs-triage` / `needs-info` / `wontfix` → not runnable; report and skip
  - The repo may have remapped these strings — check `docs/agents/triage-labels.md` for the active vocabulary. If the file is missing or the status is unrecognized, treat it as `ready-for-human` (safer to ask than to wrong-run).
- **blocked_by** — parse the `## Blocked by` section. Capture any `#N`, issue id, or filename reference. "None" / "can start immediately" → empty list.
- **body** — keep the full file content; the sub-agent will need it.

### 2. Build the dependency DAG

Construct an adjacency map `{ id → [ids that must finish first] }`. Then:

- **Validate** there are no cycles. If there is a cycle, stop and report it — don't guess which edge to break.
- **Hybrid relationship detection**: the explicit `Blocked by` list is the source of truth. If — and only if — an issue's `Blocked by` is empty *and* the issue body mentions another issue by title or obvious shared artifact (e.g. "extends the schema added in <other title>"), tentatively add that as an inferred edge **and surface it to the user for confirmation before running**. Don't infer dependencies silently — wrong inferences here either serialize work that could be parallel or, worse, cause a sub-agent to start before its prerequisite lands.

### 3. Present the execution plan

Before launching anything, show the user a plan. This is non-negotiable — sub-agents writing commits is a real side effect, so the user needs to greenlight it.

**Also scan for same-file collisions within each wave.** Read each issue body and try to identify which file(s) it will most likely touch — usually named explicitly (`src/auth.py`, `models/user.py`) or strongly implied (e.g. "add a route" in a project where routes live in one obvious file). If two issues in the same wave appear to target the same file, call it out under a `Notes:` section in the plan. Worktree isolation lets them both run fine in parallel, but the user will hit a real merge during aggregation, so they deserve a heads-up before the run, not a surprise after. Don't try to resolve it for them — just flag the pair and the file.

Format:

```
Feature: .scratch/auth/
PRD context: .scratch/auth/PRD.md (will be passed to each sub-agent)

Wave 1 (parallel, ready-for-agent):  #01, #03, #07
Wave 2 (after Wave 1):                #02 (blocked by #01), #04 (blocked by #03)
Wave 3 (after Wave 2):                #05 (blocked by #02, #04)
ready-for-human — skipped:            #06 "Pick auth provider" — needs human decision
Other statuses — skipped:             #08 (needs-triage), #09 (needs-info)

Inferred edges (please confirm):
  - #03 mentions "the user table from #01" — treating as blocked by #01
```

Ask: "Proceed with this plan? Any waves you want to adjust or HITL issues you want me to run anyway?"

Wait for approval. If the user wants to run a HITL issue, treat it as AFK for this run and note it — but the dispatch prompt for a force-run HITL issue is different from a normal AFK one (see below).

**Force-run HITL guardrail.** A HITL issue is HITL because it has a real decision in it — architecture, vendor choice, tradeoff with no obvious right answer. When the user force-runs one as AFK, a sub-agent that just charges ahead will *invent* an answer and commit it (ADR + code + follow-up issues), and the user ends up with a "decision" they never actually made buried in the history. So when you dispatch a force-run HITL issue, the sub-agent's prompt must include this constraint, in roughly these words:

> "This issue was originally marked HITL because it requires a human decision. The user chose to run it now anyway. Do the investigative work — survey the options, note constraints, draft what an ADR *would* look like — but do NOT commit a final decision. List the choices, your recommendation, and the risks of each, and stop. Don't pick a backend, don't write code that depends on the choice, don't open follow-up issues that presuppose an answer. Commit only the option analysis."

This way the force-run is still useful (the user gets a tee'd-up decision instead of a blank page) without smuggling unconfirmed calls into the repo. Flag the force-run in the final roll-up so the user knows to come review and ratify.

### 4. Prep worktrees

The user wants each sub-agent in its own git worktree so they can't step on each other's files. For each issue that will run:

- Branch name: `agent/issue-<id>-<slugified-title>` off the current HEAD (or off the blocking issue's branch — see step 5 for chained dependencies).
- Worktree location: in Claude Code, the `Agent` tool's `isolation: "worktree"` parameter creates the worktree for you — let it choose the path (typically under `.claude/worktrees/`). Only fall back to manually shelling out `git worktree add` if that parameter isn't available; in that case use `../<repo-name>-worktrees/issue-<id>/` so file watchers and IDEs don't see double.

Create the worktree right before dispatching the sub-agent, not all upfront. That keeps the working tree clean if the user aborts mid-run.

### 5. Dispatch waves

For each wave, fire all its sub-agents **in a single message** with multiple `Agent` tool calls — that's what makes them actually parallel. Pattern per call:

- `subagent_type: "general-purpose"`
- `isolation: "worktree"` — Claude Code handles the worktree creation; you don't have to shell out. (Use the manual path above only if `isolation: "worktree"` isn't honored in this environment.)
- `description`: short, e.g. `"Issue #003: add login endpoint"`
- `prompt`: a self-contained brief. The sub-agent has no memory of this conversation, so the prompt must include:
  - The full issue body (paste it).
  - **The PRD content if it exists** (`.scratch/<feature>/PRD.md`). The slices are derived from it, and judgment calls during implementation are often answered by re-reading the parent spec.
  - Where it is in the repo (working directory).
  - Acceptance criteria as the definition of done.
  - **Commit, don't push, don't PR.** One or more local commits on the branch. The main agent aggregates.
  - **Don't amend or rebase.** Just normal commits — the parent run needs a clean diff.
  - **Don't edit the issue file's `Status:` line.** Status transitions are a human/triage decision; leave it as-is. If the sub-agent wants to record progress, it can append a short note under a `## Comments` heading at the bottom of the issue file (creating the section if absent) — this matches the Matt Pocock local-tracker convention.
  - Run tests / typecheck if the project has them; if they fail, the sub-agent should fix and recommit, not hand back a broken branch.
  - Report back: list of commit SHAs, files touched, anything surprising, whether acceptance criteria are all met.

For **chained dependencies** (Wave 2 issue blocked by a Wave 1 issue), branch the dependent's worktree off the blocker's branch tip — not off main. That way the dependent sub-agent sees the prerequisite work. Note this in the prompt: "Your branch is based on <blocker-branch> which contains the work from issue #N."

For **diamond dependencies** (an issue blocked by *two or more* prior issues — e.g. #04 blocked by both #02 and #03), a single git branch can't be "based on" two tips at once, so prepare a merge base first:

1. After all of #04's blockers are done, create an integration branch off `main`: `git checkout -b agent/merge-base-04 main`
2. Merge each blocker into it in order: `git merge --no-ff agent/issue-02 && git merge --no-ff agent/issue-03`. If any merge conflicts here, **stop and surface to the user** — these are real conflicts the human needs to resolve, and silently auto-resolving them would smuggle decisions into the aggregation step. Don't try `-X ours` / `-X theirs`.
3. Create #04's worktree off this integration branch: `git worktree add ../worktree-04 -b agent/issue-04 agent/merge-base-04`
4. Tell the sub-agent in its prompt: "Your branch is based on a merge of issues #02 and #03. All their work is present in your tree."
5. Note the integration branch in the final roll-up — it's not throwaway, the user will likely want to delete it after aggregation, but until then it carries the history that #04 sits on top of.

The pre-merge step happens before the wave dispatches, in the main agent, not inside a sub-agent. It's cheap (just git operations on already-committed branches) and it keeps the sub-agent's mental model simple: "everything I need is already in my working tree."

Wait for all sub-agents in a wave to finish before starting the next wave. If any sub-agent in a wave fails or reports unmet acceptance criteria, **don't** auto-start the next wave — surface the failure and ask the user.

### 6. Summarize

After all waves complete, print a single roll-up:

- Per issue: branch name, commit count, acceptance criteria status, one-line summary of changes.
- Any issues that failed or were partially done.
- Suggested next step: review the branches, open PRs, or merge in order.

Don't auto-merge, auto-push, or auto-PR. The user said "only generate commits, main agent aggregates" — respect that.

## Why these rules

**Why explicit `Blocked by` over semantic inference?** `to-issues` already does the hard work of declaring dependencies. Re-deriving them from prose is lossy and slow. The fallback only fires when the explicit list is empty.

**Why a worktree per issue, not just branches?** Two sub-agents on the same working tree will fight over file locks, build outputs, node_modules state — and on Windows especially, the failures are confusing (EBUSY, permission denied). Worktrees keep filesystems disjoint while sharing the object database, so it's cheap.

**Why commit-only, no auto-PR?** The user explicitly chose "主智能体汇总" — main-agent aggregation. Auto-PRs from a swarm of sub-agents are noisy and hard to review. Aggregated commits let the human decide grouping.

**Why HITL issues skipped by default?** They're marked HITL because they need a human call (architecture, design, ambiguous spec). Forcing a sub-agent to guess is the worst of both worlds.

**Why surface the plan and inferred edges before running?** Sub-agent dispatch isn't free — each one consumes context, creates branches, makes commits. A 30-second confirmation step prevents 30 minutes of cleanup.

## Edge cases worth handling

- **Cycle in `Blocked by`**: stop, print the cycle, ask the user to fix the issues.
- **Issue file references a `Blocked by` that doesn't exist**: warn, don't block — treat the missing dep as satisfied but flag it in the plan.
- **Dirty working tree at start**: refuse to create worktrees off a dirty HEAD without confirmation; the sub-agents would inherit the dirt.
- **Sub-agent reports "acceptance criteria not met"**: include its diagnosis in the summary; don't quietly succeed.
- **Issues with no `Blocked by` section at all**: treat as wave 1 (can start immediately).
- **`to-issues` wrote to GitHub instead of local files**: this skill is local-files-only for now. Check `docs/agents/issue-tracker.md` — if it says GitHub or GitLab, tell the user and stop; don't silently switch sources or try to scrape `gh issue list`.
- **Multiple feature directories under `.scratch/`**: don't run across features. Ask which feature the user wants and only operate within that one — cross-feature dependencies are unlikely and cross-feature parallel commits would be hard to aggregate.
- **`Status:` line missing entirely**: treat as `ready-for-human` (skip by default, ask to force-run). Don't assume a missing status means runnable.

## Argument forms

- `/run-issues` — discover via `docs/agents/issue-tracker.md`; if multiple `.scratch/<feature>/` exist, ask which feature.
- `/run-issues auth` — feature-slug form; runs `.scratch/auth/issues/` against `.scratch/auth/PRD.md`.
- `/run-issues .scratch/auth/issues/` — explicit directory.
- `/run-issues #02 #03 #07` — only these issues (still respect their `Blocked by` — if a listed issue depends on an unlisted one whose work isn't already on the base branch, ask the user).
- `/run-issues --dry-run [...]` — print the plan and exit; don't create worktrees or dispatch agents.
- `/run-issues --force-human [...]` — also run `ready-for-human` issues with the force-run HITL guardrail applied (option-analysis only, no decision committed).
