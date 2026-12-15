# API 管理单接口测试报告 Markdown 模板

使用 `apikit api case report <reportId> --json` 获取报告后，将实际存在且有意义的字段整理为 Markdown。此文件是展示规范和模板，不是 Apikit 原始 JSON 的固定 schema；不同版本、报告类型和结果可能返回不同字段。**只显示实际返回的内容；缺失、空值或空列表通常省略，不输出空标题或臆造信息。**

## 字段选择与判定规则

- 区分命令/接口调用状态（顶层 `status`、`error_info`）与测试执行状态（`data.report_status`、API/用例状态）。调用失败时先报告获取失败，不生成虚构的测试结果。
- 按层级解释统计：`data.total_num/success_num/error_num` 通常统计 API 项；`data.total_case_num/success_case_num/error_case_num` 统计用例；单个 API 项的 `total_num/pass_num` 统计该 API 下的用例。字段缺失时结合所在对象和 `response_list` 判断，不能把这些字段一律视为同义别名。优先采用明确的报告字段，不从响应正文推算汇总通过数。
- 用例名称优先 `case_name`，缺失时回退到 `general.name`。时间、HTTP 方法和状态码可从不同层级读取；例如方法兼容 `general.method`/`general.request_method`，状态码兼容 `general.status_code`/`response.http_code`。
- 处理常见嵌套结构：`data.response_list[]` 是 API 项，API 项自己的 `response_list[]` 是用例/执行项。API 项 `report_status: error` 表示该 API 项下存在失败，不代表其全部用例失败；用例项可能没有单独的 `report_status`，结合 API 的 `pass_num/total_num`、用例 `general.match`、`response_type` 和错误原因展示单条结果。
- 通过/失败以报告状态、计数、错误原因和断言结果综合呈现。HTTP 200、`response_type: success` 或响应正文包含错误本身，都不能单独决定测试用例结论。明确区分“用例断言通过”与“业务结果符合需求”。
- 有 `match` 时呈现状态码、响应体、响应头和耗时断言；有 `error_reason`、`error_list` 或 `error_info` 时突出错误原因。
- 响应体可能是 JSON 字符串、普通文本，或嵌套于 `response.item[n].body`。能解析为 JSON 时缩进展示，否则按文本展示，不丢失原内容。
- 请求/响应头、`request_info`、`meta`、`origin_meta`、`request_meta`、`env` 及脚本报告按需呈现。令牌、密码、密钥等敏感值必须脱敏；大段低层数据可放入 `<details>` 折叠区。
- 仅在字段存在且有内容时展示 API 列表、用例/步骤详情、全局/分组前后置脚本、错误明细和附加元数据。允许跳过空的 `report_list`、`response_list`、脚本报告、环境变量等。

## Markdown 输出骨架

按报告实际内容删去不适用的占位符和区块；多 API、多用例时重复对应条目。

~~~markdown
# API 单接口测试报告

**结论：{总体结论}** · {通过数}/{总数} 个用例通过 · 通过率 {通过率}

| 项目 | 结果 |
|---|---|
| 报告 ID | {reportId；已知时填写} |
| 报告状态 | {data.report_status} |
| 执行耗时 | {data.time 或 data.origin_time} |
| 环境 | {task_env/env；存在时填写} |

## API 执行概览

| API | API ID | 分组 | 状态 | 用例结果 | 耗时 |
|---|---:|---|---|---:|---:|
| {api_name} | {api_id} | {group_id 或分组名} | {状态} | {通过数}/{总数}，失败 {失败数} | {耗时} |

## 用例详情

### {case_name 或 general.name} — {用例结论}

- API / 用例 ID：{api_id} / {case_id}
- 步骤 ID：{step_id；存在时填写}
- 类型 / 响应类型：{type} / {response_type}
- 请求：`{HTTP 方法} {request_url}`
- HTTP 状态 / 耗时：{status_code} / {耗时}
- 错误或未执行原因：{error_reason/error_list；存在时填写}

**断言结果**

| 检查项 | 结果 | 详情 |
|---|---|---|
| {状态码/响应体/响应头/耗时} | {通过/失败/未配置} | {预期、实际或阈值} |

<details>
<summary>请求详情</summary>

{请求头（敏感值脱敏）、请求体、请求元数据；按实际字段展示}

</details>

<details>
<summary>响应详情</summary>

响应体：

```json
{格式化后的 JSON；非 JSON 时使用文本代码块}
```

{响应头、响应长度、响应类型等可用信息}

</details>

## 脚本与附加信息

{仅在存在非空的全局/分组前置或后置脚本报告、错误明细、环境变化或其他有助于诊断的信息时添加。}
~~~

## 文件命名

API 管理报告默认保存到项目根目录下 `.apikit/api-management/reports/api-case-report-<reportId>.md`。如果目标文件已存在，避免覆盖用户可能编辑过的报告，改用带时间戳的文件名。用户明确要求不保存或指定其他路径时遵循用户要求。