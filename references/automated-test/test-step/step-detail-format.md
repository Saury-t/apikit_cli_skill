# 步骤详情的 API 文档输出格式

使用 `apikit test case step get --conn-id <stepId> --case-id <caseId> --json` 获取原始响应。读取 `single_case_info` 及其 `case_data`，将配置渲染为下面的 Markdown 接口文档。标题与表格突出接口本身；步骤 ID、用例 ID、顺序和时间放在末尾的“步骤元信息”。本文中的代码围栏只用于 Markdown 展示；如果把脚本写回步骤 JSON，必须保存不带围栏和 HTML 实体的纯 JavaScript 源码。

````md
# {接口名称}

`{HTTP 方法} {请求 URL}`

{步骤说明；没有则省略}

## 请求

| 项目 | 内容 |
|---|---|
| 方法 | {GET / POST / PUT / DELETE / HEAD / OPTIONS / PATCH} |
| URL | `{完整 URL}` |
| 请求体类型 | {form-data / raw / JSON / XML；无请求体则写“无”} |

### 路径参数

| 参数 | 值 | 类型 | 说明 |
|---|---|---|---|
| `{参数名}` | `{参数值或变量}` | {类型} | {说明} |

### Query 参数

| 参数 | 值 | 类型 | 说明 |
|---|---|---|---|
| `{参数名}` | `{参数值或变量}` | {类型} | {说明} |

### 请求头

| Header | 值 |
|---|---|
| `Content-Type` | `application/json` |

### 请求体

```json
{JSON 请求体；其他类型用对应代码块或参数表}
```

## 预期响应校验

| 校验项 | 规则 |
|---|---|
| HTTP 状态码 | {启用时的期望状态码} |
| 响应体 | {启用时的匹配方式与规则} |
| 响应头 | {启用时的匹配规则} |
| 响应时间 | {启用时的阈值及计时类型} |

## 脚本与变量

### 前置脚本

```javascript
{script.before}
```

### 后置脚本

```javascript
{script.after}
```

## 执行设置

| 设置 | 值 |
|---|---|
| 失败后继续 | {是 / 否} |
| 步骤延迟 | {毫秒} |
| 重试 | {启用时的次数与间隔} |

## 步骤元信息

| 项目 | 值 |
|---|---|
| 步骤 ID | `{conn_id}` |
| 用例 ID | `{case_id}` |
| 执行顺序 | {order_number} |
| 创建时间 | {create_time} |
| 更新时间 | {update_time} |
````

渲染规则：

- HTTP 方法取 `single_case_info.api_request_type`，映射见 [字段枚举与生成规则](templates-rules.md)；URL 优先取 `case_data.url`，其次取接口地址字段。请求体类型取 `case_data.request_type`。
- 路径、Query、Header、Body 分别取 `case_data.restful_param`、`url_param`、`headers`、`params`。只展示已启用的参数；没有某类参数时省略该小节，避免大量“无”的项目符号。请求体若不能可靠还原成 JSON，就用参数表展示，不要猜测结构。
- 校验项从 `status_code_verification`、`response_result_verification`、`response_header_verification`、`response_time_verification` 读取；仅展示 `check_status` 已开启或响应中明确存在的规则。这里是**预期校验**，不是本次运行的实际响应。
- 脚本取 `case_data.script.before/after`，为空的小节省略。无脚本且无变量提取时，整个“脚本与变量”章节可省略。
- 步骤元信息中没有返回的字段写“未提供”或省略。不要补造状态码、响应示例、字段说明、参数类型或时间。
