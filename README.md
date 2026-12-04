# Eolink Apikit CLI Skill

这个 Skill 提供 [Eolink Apikit CLI](https://github.com/Saury-t/apikit_cli) 的命令使用说明，帮助 AI 助手与 Eolink Apikit 交互，更高效地管理接口文档、环境配置及执行自动化测试。

## 安装

1. 先按 [CLI 安装说明](https://github.com/Saury-t/apikit_cli#readme) 安装命令行工具，并运行 `apikit -h` 确认可以使用。
2. [下载本仓库 ZIP](https://github.com/Saury-t/apikit_cli_skill/archive/refs/heads/main.zip) 并解压，将目录命名为 `apikit-cli-skill`，放入所用 AI 助手的 skills 目录。以 Codex 为例，Windows 放在 `%USERPROFILE%\.codex\skills\apikit-cli-skill`，macOS 放在 `~/.codex/skills/apikit-cli-skill`。
3. 确认该目录下直接包含 `SKILL.md` 和 `references/`。

## 包含的说明

- **API 管理**：接口列表、Swagger 详情与导入、单接口用例、版本、分支和环境命令。
- **自动化测试**：分支、分组、场景用例、测试步骤、环境、执行任务和报告命令。
- **共用规则**：环境 JSON 模板与单接口测试用例覆盖规则。

从 [SKILL.md](SKILL.md) 选择对应命令的说明文件。实际命令选项以本机 `apikit <命令> --help` 为准。
