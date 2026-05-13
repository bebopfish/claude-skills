---
name: mvn-clean-install
description: 在当前或指定的 Maven 子项目目录下执行 mvn clean package，并报告构建结果
---

执行以下工作流：

1. 确定构建目录：
   - 若用户提供了 $ARGUMENTS（如 `tiap-actn`），则切换到该子项目目录
   - 否则使用当前工作目录
2. 确认目录下存在 `pom.xml`，若不存在则报错提示
3. 运行 `mvn clean package -f <目录>/pom.xml`（跳过测试则加 `-DskipTests`，若用户在 $ARGUMENTS 中指定了 `-DskipTests` 则遵从）
4. 构建成功后，告知用户生成的 JAR/WAR 文件路径（通常在 `target/` 下）
5. 构建失败时，从输出中提取关键报错信息展示给用户，帮助快速定位问题
