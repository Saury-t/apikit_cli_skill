---
name: apikit-cli-skill
description: |
  Eolink Apikit CLI 是用于与 Eolink Apikit 交互的命令行工具，旨在帮助开发者更高效地管理接口文档、环境配置及执行自动化测试。
---

# Eolink Apikit CLI

Eolink Apikit CLI 是用于与 Eolink Apikit 交互的命令行工具，旨在帮助开发者更高效地管理接口文档、环境配置及执行自动化测试。

按命令类型读取对应说明文件；命令选项以本机 `apikit <命令> --help` 为准。API 管理项目使用配置中的 `projectId`，自动化测试项目使用 `testProjectId`。

## API 管理

| 类型 | 命令 | 使用说明 |
|---|---|---|
| 接口管理 | `apikit api list/get/import` | [接口列表、Swagger 详情与导入](references/api-management/cli-api.md) |
| 用例管理 | `apikit api case ...` | [用例新增、查询、编辑、删除、执行与报告](references/api-management/cli-case.md)、[用例 JSON 模板与生成规则](references/api-management/case-templates.md) |
| 版本分支管理 | `apikit api version ...`、`apikit api branch ...` | [版本管理](references/api-management/cli-version.md)、[分支管理](references/api-management/cli-branch.md) |
| 环境管理 | `apikit env api ...`、`apikit env host ... -m api` | [API 环境命令](references/api-management/cli-env.md)、[共用环境 JSON 模板](references/common/environment/env-templates.md)、[环境更新示例](references/common/environment/env-update-guide.md) |

## 自动化测试

| 类型 | 命令 | 使用说明 |
|---|---|---|
| 分支管理 | `apikit test branch ...` | [分支命令](references/automated-test/cli-branch.md) |
| 分组管理 | `apikit test group ...` | [分组命令](references/automated-test/cli-group.md) |
| 场景用例管理 | `apikit test case add` | [用例命令](references/automated-test/cli-case.md) |
| 测试步骤管理 | `apikit test case step add/get`、`apikit test case edit` | [新增、查看、编辑步骤](references/automated-test/test-step/cli-step.md)、[步骤详情输出格式](references/automated-test/test-step/step-detail-format.md)、[步骤 JSON 模板](references/automated-test/test-step/templates.md)、[字段枚举与生成规则](references/automated-test/test-step/templates-rules.md)、[脚本规范](references/automated-test/test-step/eolink-script-rules.md) |
| 环境管理 | `apikit env test ...`、`apikit env host ...` | [环境命令](references/automated-test/cli-env.md)、[环境 JSON 模板](references/common/environment/env-templates.md)、[环境更新示例](references/common/environment/env-update-guide.md) |
| 即时执行 | `apikit test case exec` | [执行命令](references/automated-test/cli-execute.md) |
| 测试任务 | `apikit test task ...` | [任务命令](references/automated-test/cli-task.md) |
| 报告管理 | `apikit test report ...` | [报告命令](references/automated-test/report/cli-report.md)、[报告详情模板](references/automated-test/report/report-survey-template.md)、[分析提示](references/automated-test/report/analysis_tips.md) |

## 测试规则

- [单接口测试用例覆盖规则](references/common/test-rules/single-api-case-coverage.md)

