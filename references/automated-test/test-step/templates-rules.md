# Apikit 测试用例字段枚举值与生成原则

## 1. 字段枚举值定义

### api_request_type (请求方法)
- `'0'`: POST, `'1'`: GET, `'2'`: PUT, `'3'`: DELETE, `'4'`: HEAD, `'5'`: OPTIONS, `'6'`: PATCH

### request_type (请求体类型)
- `0`: form-data, `1`: raw, `2`: json, `3`: xml

### param_type (请求参数数据类型 - 通用)
- `"0"`: string, `"1"`: array, `"2"`: object, `"3"`: number, `"4"`: null, `"5"`: json, `"6"`: int, `"7"`: float, `"8"`: double, `"9"`: date, `"10"`: datetime, `"11"`: boolean

### resultParam.param_type (提取变量专用类型)
- `0`: string, `1`: int, `2`: bool, `3`: float, `4`: array, `5`: object, `6`: null, `7`: number

### match_rule (内容校验规则)
- `0`: 不校验, `1`: 值-等于, `2`: 值-不等于, `3`: 值-大于, `4`: 值-小于, `5`: 正则匹配, `6`: 长度-等于, `7`: 长度-不等于, `8`: 长度-大于, `9`: 长度-小于, `10`: 值-包含, `11`: 值-大于等于, `12`: 值-小于等于, `13`: 值-不包含

### response_time_verification (响应时间校验)
- **project_timeout_setting**: `project` (跟随项目), `customize` (自定义)
- **timeout_limit_type**: `totalTime` (请求总时间), `firstByte` (首字节返回时间)

### result_param_type (参数提取方式)
- `jsonPath`, `xpath`, `json`, `xml`, `raw`, `binary` **[必须小写，jsonPath 除外]**

### result_param_json_type (提取结果的 JSON 类型)
- `object`, `array`

## 2. 生成原则 (Generation Principles)

### A. 后置脚本强制规范 [最高优先级]
凡涉及变量提取，**必须**在 `data.case_data.script.after` 中编写脚本。触发条件：
- 方案中出现"提取变量"、"从返回值中提取"等关键词
- 任何步骤使用了 `{{变量名}}` 的引用（说明有上游依赖）
- 需要从响应体或响应头中获取数据供后续步骤使用

**违反此规范的 JSON 视为无效，必须重新生成。**

### B. 请求体类型精准映射 [强制要求]
根据已确认的接口 Content-Type 准确映射 `request_type` 枚举值；来源可以是 Eolink 现有文档、OpenAPI/Swagger 或明确的测试需求：

**接口定义明确时**：OpenAPI/Swagger 可读取 `requestBody.content` 的 key；现有接口文档或需求明确了 Content-Type 时按其值映射：
- `application/json` → `request_type: 2`
- `application/x-www-form-urlencoded` 或 `multipart/form-data` → `request_type: 0`
- `text/plain` / `application/octet-stream` → `request_type: 1`
- `application/xml` → `request_type: 3`

**方法默认**：若已确认的接口定义未声明请求体：
- POST/PUT/PATCH：默认 `request_type: 2`（json）
- GET/DELETE/HEAD：不需要请求体

**禁止猜测**：如果资料冲突、结构异常或无法明确判断，先核对已有接口配置；仍无法确定时标记待确认，不生成依赖该格式的可执行步骤。

### C. 路径参数和 Query 参数强制提取 [强制要求]

**REST 参数（路径参数）**：
- 从已确认的接口定义中提取所有路径参数；OpenAPI/Swagger 对应 `parameters[in=path]`
- 写入 JSON 的 `case_data.restful_param` 数组
- 拼接到 `case_data.url` 中，格式：`/api/users/{userId}/orders/{orderId}`
- 若参数值来自上游步骤，使用 `{{变量名}}`：`/api/users/{{userId}}`

**Query 参数**：
- 从已确认的接口定义中提取所有 Query 参数；OpenAPI/Swagger 对应 `parameters[in=query]`
- 写入 JSON 的 `case_data.url_param` 数组
- 拼接到 `case_data.url` 末尾，格式：`/api/users?page=1&size=10`
- 若参数值来自上游步骤，使用 `{{变量名}}`：`/api/orders?userId={{userId}}`

**禁止遗漏**：生成可执行步骤时，不遗漏已确认接口定义中的 REST 或 Query 参数。

### D. 按需生成 (Strictly On-Demand)
除了上述强制项外，以下字段若无相关需求，严禁生成：
- `response_result_verification` (返回体校验)
- `response_time_verification` (响应时间校验)
- `response_header_verification` (返回头校验)
- `resultParam` / `result_param_type` / `result_param_json_type`（仅当不用脚本提取时）
- `response_header` (Header 提取)
- `advanced_setting` (高级设置)
- `retry_setting` (重试设置)

2. **数值合法性**：即使 `retry_setting.enable` 为 `false`，如果生成了该对象，其 `times` 和 `interval` 也必须符合范围限制。
3. **结构精简**：未启用的可选功能应直接从 JSON 中移除。
5. **变量提取强制脚本化**：**[核心规范]** 凡涉及变量提取，必须在 `data.case_data.script.after` 中编写后置脚本，参考 [Eolink 脚本规范](eolink-script-rules.md)。
