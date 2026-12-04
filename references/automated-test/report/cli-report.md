# 自动化测试报告命令

## `apikit test report list`

列出 CLI 保存的报告记录；无其他选项。记录中显示的 ID 或序号可传给 `report get`。

## `apikit test report get`

`apikit test report get <idOrIndex> --type test_case --download only_error` 查询报告详情。

| 选项 | 用途 |
|---|---|
| `<idOrIndex>` | 报告 ID 或列表序号 |
| `--type <type>` | `test_case` 或 `timed_task`；默认 `test_case` |
| `--email <emails>` | 发送到邮箱 |
| `--download <type>` | `all` 全部、`only_error` 仅失败项 |

## `apikit test report survey`

`apikit test report survey <reportId> <caseId> --type open_api` 获取指定报告中某个场景用例的概况与步骤数据。`--type` 支持 `open_api`、`manual`、`timed_task`，默认 `open_api`。字段识别与输出示例见 [报告详情模板](report-survey-template.md)。返回的 `conn_id` 可用于 `apikit test case step get` 或 `apikit test case edit`。

## `apikit test report clean`

清空 CLI 的报告缓存。此命令会删除本地缓存记录；需要保留历史序号或记录时先保存。

## 获取与分析报告

用 `apikit test report get <reportId> --type test_case --download only_error` 获取失败项列表，始终显式传递 `--type test_case`。若返回为空或报告尚未完成，每次等待至少 30 秒后重查同一命令；最多重试 6 次（累计最多等待 180 秒）。仍没有内容时提示超时，请用户手动检查。

对失败用例运行 `apikit test report survey <reportId> <caseId>`，取得步骤的请求和响应详情。结合 [报告详情模板](report-survey-template.md) 与 [分析提示](analysis_tips.md) 输出易读的失败分析，并根据失败原因定位需要修复的步骤或配置。
