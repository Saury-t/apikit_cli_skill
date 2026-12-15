# API 管理项目单接口测试用例模板（新增与编辑）

本文件定义 `apikit api case add` / `apikit api case edit` 的 `-b/--body` 所传 JSON 的结构、字段枚举与生成规则。

- 命令与参数见 [API 管理用例命令](cli-case.md)。
- 用到的枚举值与生成原则与 [字段枚举与生成规则](../automated-test/test-step/templates-rules.md)、[Eolink 脚本规范](../automated-test/test-step/eolink-script-rules.md) 保持一致，但**本页定义的结构优先**（单接口用例的 `case_data` 与场景步骤的 `case_data` 不是同一套字段）。

## 1. 命令与 body 的对应关系

```text
apikit api case add  -a <apiId> -b <json字符串或文件路径>
apikit api case edit <caseId>   -b <json字符串或文件路径>
```

| 命令 | CLI 自动覆盖的字段 | body 里必须自己给 |
|---|---|---|
| `add` | `space_id`、`project_id`、`api_id`（取 `-a`） | `case_name`、`case_data`、各项校验… |
| `edit` | `space_id`、`project_id`、`case_id`（取位置参数 `<caseId>`） | 需要保留/修改的其余字段（**整体覆盖**） |

- 开始生成前，确认项目根目录下有 `.apikit/api-management/cases/`，没有则创建。将 body 保存到该目录，例如 `.apikit/api-management/cases/api-case-add.json`，再将此路径传给 `apikit api case add -a <apiId> -b .apikit/api-management/cases/api-case-add.json`；编辑文件保存为 `.apikit/api-management/cases/api-case-edit.json`，再执行 `apikit api case edit <caseId> -b .apikit/api-management/cases/api-case-edit.json`。
- `space_id` / `project_id` 写空字符串 `""` 即可，CLI 会用本地配置覆盖，不要自己编造。
- `edit` 是**覆盖式更新**：先用 `apikit api case get <caseId>` 读取原用例，保留不需要改动的字段，再整体提交。不要把 `get` 的响应外层结构直接当 body。

## 2. 新增 vs 编辑：字段差异

| 字段 | add | edit | 说明 |
|---|---|---|---|
| `api_id` | 由 `-a` 指定 | 不需要 | 用例所属接口 |
| `case_id` | 不需要 | 由位置参数指定 | 目标用例 |
| `case_name` | 必填 | 需要保留或修改 | 用例名称 |
| 其余字段 | 按需生成 | **必须回填原值**，否则被清空 | 覆盖式更新 |

## 3. 新增用例 JSON 模板

```json
{
    "space_id": "",
    "project_id": "",
    "api_id": "175968",
    "priority": "P0",
    "case_name": "正常请求",
    "tags": ["smoke"],
    "case_data": {
        "url": "/api/test",
        "api_request_type": "0",
        "request_type": 2,
        "api_request_param_json_type": 0,
        "message_encoding": "utf-8",
        "headers": [
            { "header_name": "Content-Type", "header_value": "application/json", "checkbox": true }
        ],
        "params": [
            { "param_type": "0", "param_key": "name", "param_info": "demo", "checkbox": true, "child_list": [] }
        ],
        "url_param": [],
        "restful_param": [],
        "raw": "",
        "script": { "before": "", "after": "" }
    },
    "status_code_verification": {
        "check_status": true,
        "status_code": "200"
    },
    "response_result_verification": {
        "check_status": true,
        "param_match": "jsonPath",
        "match_rule": [
            {
                "param_key": "$.status",
                "param_info": "success",
                "match_rule": "1",
                "check_exist": "1",
                "check_param_type": "0",
                "param_type": "0",
                "param_name": "接口状态",
                "child_list": []
            }
        ]
    },
    "response_time_verification": {
        "check_status": true,
        "project_timeout_setting": "project",
        "timeout_limit": 5000,
        "timeout_limit_type": "totalTime"
    },
    "response_header_verification": {
        "check_status": false,
        "match_rule": [
            {
                "header_name": "Content-Type",
                "header_value": "application/json",
                "check_exist": "1",
                "match_rule": 0
            }
        ]
    },
    "advanced_setting": {
        "request_redirect": 1,
        "check_ssl": 0,
        "send_eo_token": 1,
        "send_nocache_token": 0
    }
}
```

## 4. 编辑用例 JSON 模板

结构与新增完全一致，区别仅在于：用 `case_id` 取代 `api_id`（并且 `case_id` 由命令位置参数覆盖）。**编辑为覆盖式更新，未提交的字段会被清空**，因此需先用 `apikit api case get <caseId>` 读取原用例，把要保留的字段一并回填。

```json
{
    "space_id": "",
    "project_id": "",
    "case_id": 39819,
    "priority": "P1",
    "case_name": "正常请求（已调整）",
    "tags": ["smoke", "p1"],
    "case_data": {
        "url": "/api/test",
        "api_request_type": "0",
        "request_type": 2,
        "api_request_param_json_type": 0,
        "message_encoding": "utf-8",
        "headers": [
            { "header_name": "Content-Type", "header_value": "application/json", "checkbox": true }
        ],
        "params": [
            { "param_type": "0", "param_key": "name", "param_info": "demo-edit", "checkbox": true, "child_list": [] }
        ],
        "url_param": [],
        "restful_param": [],
        "raw": "",
        "script": { "before": "", "after": "" }
    },
    "status_code_verification": {
        "check_status": true,
        "status_code": "200"
    },
    "response_result_verification": {
        "check_status": true,
        "param_match": "jsonPath",
        "match_rule": [
            {
                "param_key": "$.status",
                "param_info": "success",
                "match_rule": "1",
                "check_exist": "1",
                "check_param_type": "0",
                "param_type": "0",
                "param_name": "接口状态",
                "child_list": []
            }
        ]
    },
    "response_time_verification": {
        "check_status": true,
        "project_timeout_setting": "project",
        "timeout_limit": 5000,
        "timeout_limit_type": "totalTime"
    },
    "response_header_verification": {
        "check_status": false,
        "match_rule": [
            {
                "header_name": "Content-Type",
                "header_value": "application/json",
                "check_exist": "1",
                "match_rule": 0
            }
        ]
    },
    "advanced_setting": {
        "request_redirect": 1,
        "check_ssl": 0,
        "send_eo_token": 1,
        "send_nocache_token": 0
    }
}
```

## 5. 字段说明

### A. 根级字段

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `space_id` | string | 是 | 留空 `""`，CLI 覆盖 |
| `project_id` | string | 是 | 留空 `""`，CLI 覆盖 |
| `api_id` | string | add 必填 | 接口文档 ID；CLI 用 `-a` 覆盖 |
| `case_id` | number | edit 必填 | 用例 ID；CLI 用位置参数覆盖 |
| `case_name` | string | 是 | 用例名称 |
| `priority` | string | 否 | `P0`~`P9`，默认 `P0`，越小优先级越高 |
| `tags` | string[] | 否 | 用例标签（覆盖式更新） |
| `case_data` | object | 是 | 请求配置，见 B |
| `status_code_verification` | object | 否 | HTTP 状态码断言，见 C |
| `response_result_verification` | object | 否 | 响应体断言，见 C |
| `response_time_verification` | object | 否 | 响应时间断言，见 C |
| `response_header_verification` | object | 否 | 响应头断言，见 C |
| `advanced_setting` | object | 否 | 高级设置，见 D |

### B. 请求配置 `case_data`

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `url` | string | 是 | 请求路径；REST 参数与 query 参数都拼进 URL |
| `api_request_type` | string | 是（HTTP） | 请求方法，枚举见第 6 节 |
| `request_type` | integer | 是 | 请求体类型，枚举见第 6 节；**按接口 Content-Type 如实映射** |
| `api_request_param_json_type` | number | json 时建议填 | 请求体 JSON 根类型：`0` object，`1` array |
| `message_encoding` | string | 是 | `utf-8` / `gbk`，默认 `utf-8` |
| `headers` | object[] | 按接口定义 | `{header_name, header_value, checkbox}`；接口声明的请求头必须生成 |
| `params` | object[] | 按接口定义 | 请求体字段：`{param_type, param_key, param_info, checkbox, child_list?}` |
| `url_param` | object[] | 按接口定义 | query 参数：`{param_key, param_info, checkbox}` |
| `restful_param` | object[] | 按接口定义 | 路径参数：`{param_key, param_info, checkbox}` |
| `raw` | string | 否 | `request_type=1`（raw）时的原始报文体；json/form 场景留空 |
| `script` | object | 否 | `{before, after}` 脚本；变量提取必须写在 `after` |

### C. 断言字段

四类断言都建议按模板给出完整骨架，实际使用时再按需开启（`check_status`）或调整规则，避免下游工具读到残缺结构。

**C1. `status_code_verification`（HTTP 状态码断言）**

| 字段 | 类型 | 说明 |
|---|---|---|
| `check_status` | boolean | 是否启用 |
| `status_code` | **string** | 期望状态码，如 `"200"`；注意是字符串 |

**C2. `response_result_verification`（响应体断言）**

| 字段 | 类型 | 说明 |
|---|---|---|
| `check_status` | boolean | 是否启用 |
| `param_match` | string | 匹配方式，必填，取值见第 6 节（`jsonPath`/`xPath`/`json`/`xml`/`totalMatch`/`regexMatch`） |
| `match_rule` | object[] | 校验规则列表；`totalMatch`/`regexMatch` 时该项可为字符串 |

`match_rule` 元素：

| 字段 | 类型 | 说明 |
|---|---|---|
| `param_key` | string | JSONPath 或字段名，如 `$.status` |
| `param_info` | string | 期望值 |
| `match_rule` | string | 校验规则编码，见第 6 节，如 `"1"` 等于 |
| `check_exist` | string | 是否必含，`"0"` 否 `"1"` 是 |
| `check_param_type` | string | 是否校验数据类型，`"0"` 否 `"1"` 是 |
| `param_type` | string | 期望的数据类型编码 |
| `param_name` | string | 字段说明 |
| `child_list` | string[] | 子字段，数组元素校验时使用 |

**C3. `response_time_verification`（响应时间断言）**

| 字段 | 类型 | 说明 |
|---|---|---|
| `check_status` | boolean | 是否启用 |
| `project_timeout_setting` | string | `project`（跟随项目）/ `customize`（自定义） |
| `timeout_limit` | number | 阈值（毫秒），如 `5000` |
| `timeout_limit_type` | string | `totalTime`（请求总时间）/ `firstByte`（首字节时间） |

**C4. `response_header_verification`（响应头断言）**

| 字段 | 类型 | 说明 |
|---|---|---|
| `check_status` | boolean | 是否启用 |
| `match_rule` | object[] | 校验规则列表 |

`match_rule` 元素：

| 字段 | 类型 | 说明 |
|---|---|---|
| `header_name` | string | 响应头名称，如 `Content-Type` |
| `header_value` | string | 期望值 |
| `check_exist` | string | 是否必含，`"0"` 否 `"1"` 是（编辑接口为字符串） |
| `match_rule` | integer | 校验内容：`0`、`1`、`2`（整数） |

### D. 高级设置 `advanced_setting`（可选，默认不生成）

| 字段 | 说明 |
|---|---|
| `request_redirect` | `1` 跟随重定向，`0` 否 |
| `check_ssl` | `1` 校验 SSL，`0` 否 |
| `send_eo_token` | `1` 发送 Eolink Token 头，`0` 否 |
| `send_nocache_token` | `1` 发送 no-cache 头，`0` 否 |

## 6. 枚举值

### `api_request_type`（请求方法，字符串）
`"0"` POST、`"1"` GET、`"2"` PUT、`"3"` DELETE、`"4"` HEAD、`"5"` OPTIONS、`"6"` PATCH

### `request_type`（请求体类型，整数）
`0` form-data、`1` raw、`2` json、`3` xml

### `api_request_param_json_type`（JSON 根类型）
`0` object、`1` array

### `message_encoding`
`utf-8`、`gbk`

### `params[].param_type`（单接口用例专用）
平台接口定义限定为 `"0"`、`"8"`、`"12"`、`"13"`、`"14"`、`"15"`；定义中未给出完整语义。默认使用 `"0"`（string）承载文本字段；接口文档明确要求其他类型时按平台实际取值，**无法确认时向用户询问，不要臆造**。注意此枚举与场景步骤的通用 `param_type`（`"0"`~`"11"`）不同，不要混用。

### `response_result_verification.param_match`
`jsonPath`、`xPath`、`json`、`xml`、`totalMatch`、`regexMatch`（大小写敏感，`xPath` 的 P 大写）

### `response_result_verification.match_rule[].match_rule`
`"0"` 不校验、`"1"` 等于、`"2"` 不等于、`"3"` 大于、`"4"` 小于、`"5"` 正则匹配、`"6"` 长度等于、`"7"` 长度不等于、`"8"` 长度大于、`"9"` 长度小于、`"10"` 包含、`"11"` 大于等于、`"12"` 小于等于

### `response_time_verification`
- `project_timeout_setting`：`project`（跟随项目）、`customize`（自定义）
- `timeout_limit_type`：`totalTime`（请求总时间）、`firstByte`（首字节时间）

### `response_header_verification.match_rule[].match_rule`
`0`、`1`、`2`（整数）

### `priority`
`P0`~`P9`，默认 `P0`

## 7. 生成规则

### A. 请求体类型精准映射 [强制]
按已确认的接口 Content-Type 映射 `request_type`；来源可以是 Eolink 现有文档、OpenAPI/Swagger 或明确的测试需求。OpenAPI/Swagger 存在时读取 `requestBody.content` 的 key：

| Content-Type | `request_type` | 请求体怎么写 |
|---|---|---|
| `application/json` | `2` | 用 `params[]` 描述根对象字段，`api_request_param_json_type` 设 `0`（对象）或 `1`（数组） |
| `application/x-www-form-urlencoded`、`multipart/form-data` | `0` | 表单字段逐条写进 `params[]` |
| `text/plain`、`application/octet-stream` | `1` | 原始报文写入 `raw` |
| `application/xml` | `3` | XML 字符串写入 `raw`（或按平台实际字段） |

接口定义未声明请求体时：POST/PUT/PATCH 默认 `2`；GET/DELETE/HEAD 不需要请求体（`params`、`raw` 留空）。若不同资料对请求体格式有冲突，先核对已有接口配置；仍无法判断时标记待确认，禁止猜测。

### B. 请求头 [强制]
接口定义中的每个必填请求头都要写入 `headers`，并将 `checkbox` 置 `true`。OpenAPI/Swagger 的对应来源是 `parameters[in=header]`。例如 Open API 的 `Eo-Secret-Key`、登录 token 头等。

### C. 路径参数与 query 参数 [强制]
- 已确认的路径参数（OpenAPI/Swagger 为 `parameters[in=path]`）→ 同时写入 `restful_param[]` 并把值拼进 `url`，格式 `/api/users/{userId}`；来自上游变量时写 `{{变量名}}`。
- 已确认的 Query 参数（OpenAPI/Swagger 为 `parameters[in=query]`）→ 同时写入 `url_param[]` 并拼到 `url` 末尾，格式 `/api/users?page=1&size=10`；变量写 `{{变量名}}`。
- 两者都只保留 `param_key`、`param_info`、`checkbox`（单接口用例的这两类参数没有 `param_type`）。

### D. 变量提取必须脚本化 [最高优先级]
单接口用例的 `case_data` **没有** `resultParam` 字段，所以不能靠字段声明从响应里取变量。凡需要提取、且后续出现 `{{变量名}}`（或需要跨用例共享）时，必须在 `case_data.script.after` 中用 Eolink 内置函数提取并写环境变量：

```javascript
// 获取返回体并解码
var responseData = eo.json.decode(eo.http.response.get());
// JSONPath 提取目标字段
var token = eo.jsonpath('$.data.token', responseData);
// 校验后写入环境变量
if (token) {
    eo.env.param.set('token', token);
    eo.info('成功提取 token: ' + token);
} else {
    eo.error('token 提取失败，请检查返回结构');
}
```

禁止使用 `pm.response.json()`、`console.log()`、`axios`、`fetch()` 等非 Eolink 调用；注释与输出用简体中文；失败用 `eo.error()`。

### E. 断言与可选块的处理
- 所有适用的断言默认开启（check_status: true）；只有用户或接口契约明确要求不校验时，才设置为 false。
- 至少保留 `status_code_verification`（通常 `check_status: true`、`status_code: "200"`）。
- 四类断言建议都按第 3 节的完整骨架给出：需要校验时把 `check_status` 置 `true` 并填好 `match_rule`；不需要时把 `check_status` 置 `false` 但保留结构（`match_rule` 可为空数组），避免下游工具读到残缺字段。
- `response_result_verification` 启用时 `param_match` 不能为空、`match_rule` 至少一条；不启用时 `param_match` 仍建议给出默认值（如 `jsonPath`）。
- 已知业务成功码、错误码或关键响应值时，为对应场景配置具体值断言；只校验 HTTP 200 或字段存在不能证明业务成功。测试依据未给出确定值时，不编造值断言，并记录尚未验证的业务结果。
- `advanced_setting`、`tags` 等与校验无关的字段无需求时可省略，保持精简。
- 根据接口契约或测试需求选择 match_rule：值等于使用 "1"，不等于、包含、正则、范围等情况使用对应规则；只有只要求字段存在时才使用 "0"，并按规则填写 param_info。

### F. 数值与类型合法
- `status_code` 用字符串（`"200"`）。
- `request_type`、`api_request_param_json_type` 用整数；`api_request_type` 用字符串。
- `checkbox`、`check_status` 用布尔值。
- 各枚举值必须落在第 6 节范围内。

## 8. 提交用例前检查清单

1. `space_id`、`project_id` 为 `""`；`add` 的 `api_id` 或 `edit` 的 `case_id` 已由命令参数提供。
2. `request_type` 与已确认的接口 Content-Type 对应（第 7 节 A）。
3. 接口声明的请求头、路径参数、query 参数无遗漏（第 7 节 B、C）。
4. 有变量提取时，`script.after` 已按 Eolink 规范编写，且 `{{变量}}` 有来源。
5. 四类断言结构完整：`status_code` 为字符串；`response_result_verification.param_match` 非空且启用时 `match_rule` 至少一条；`response_time_verification` 的 `timeout_limit` 为数字、`timeout_limit_type` 合法；`response_header_verification.match_rule[].match_rule` 为整数 `0/1/2`。
6. 枚举值合法、`message_encoding` 为 `utf-8`。
7. `edit` 时已回填要保留的原字段（含四类断言与 `advanced_setting`），避免被覆盖清空。
8. 提交后用 `apikit api case get <caseId>` 核对结果。

## 9. 完整示例

### 示例 1：为「新增API测试用例」接口（`POST /v2/api_studio/management/test_case/add`）新增用例

```json
{
  "space_id": "",
  "project_id": "",
  "api_id": "48599404",
  "priority": "P0",
  "case_name": "新增API测试用例-正常场景",
  "tags": ["open-api", "smoke"],
  "case_data": {
    "url": "/v2/api_studio/management/test_case/add",
    "api_request_type": "0",
    "request_type": 2,
    "api_request_param_json_type": 0,
    "message_encoding": "utf-8",
    "headers": [
      { "header_name": "Eo-Secret-Key", "header_value": "{{eo_secret_key}}", "checkbox": true },
      { "header_name": "Content-Type", "header_value": "application/json", "checkbox": true }
    ],
    "params": [
      { "param_type": "0", "param_key": "space_id", "param_info": "{{space_id}}", "checkbox": true },
      { "param_type": "0", "param_key": "project_id", "param_info": "{{project_id}}", "checkbox": true },
      { "param_type": "0", "param_key": "api_id", "param_info": "175968", "checkbox": true },
      { "param_type": "0", "param_key": "case_name", "param_info": "open-api-新用例", "checkbox": true },
      { "param_type": "0", "param_key": "priority", "param_info": "P2", "checkbox": true }
    ],
    "url_param": [],
    "restful_param": [],
    "raw": "",
    "script": {
      "before": "",
      "after": "// 提取新增用例 ID 供后续使用\nvar responseData = eo.json.decode(eo.http.response.get());\nvar caseId = eo.jsonpath('$.case_id', responseData);\nif (caseId) {\n    eo.env.param.set('new_case_id', caseId);\n    eo.info('成功提取新增用例 ID: ' + caseId);\n} else {\n    eo.error('用例 ID 提取失败，请检查返回结构');\n}"
    }
  },
  "status_code_verification": { "check_status": true, "status_code": "200" },
  "response_result_verification": {
    "check_status": true,
    "param_match": "jsonPath",
    "match_rule": [
      {
        "param_key": "$.status",
        "param_info": "success",
        "match_rule": "1",
        "check_exist": "1",
        "check_param_type": "0",
        "param_type": "0",
        "param_name": "接口状态",
        "child_list": []
      }
    ]
  }
}
```

### 示例 2：编辑上述用例（`case_id` 由命令位置参数指定，body 内也回填）

编辑为覆盖式更新，示例保留原用例的断言与高级设置，仅调整名称、优先级与请求参数，避免未提交的字段被清空。

```json
{
    "space_id": "",
    "project_id": "",
    "case_id": 39819,
    "priority": "P1",
    "case_name": "新增API测试用例-正常场景（已调整）",
    "tags": ["open-api", "smoke", "p1"],
    "case_data": {
        "url": "/v2/api_studio/management/test_case/add",
        "api_request_type": "0",
        "request_type": 2,
        "api_request_param_json_type": 0,
        "message_encoding": "utf-8",
        "headers": [
            { "header_name": "Eo-Secret-Key", "header_value": "{{eo_secret_key}}", "checkbox": true },
            { "header_name": "Content-Type", "header_value": "application/json", "checkbox": true }
        ],
        "params": [
            { "param_type": "0", "param_key": "space_id", "param_info": "{{space_id}}", "checkbox": true, "child_list": [] },
            { "param_type": "0", "param_key": "project_id", "param_info": "{{project_id}}", "checkbox": true, "child_list": [] },
            { "param_type": "0", "param_key": "api_id", "param_info": "175968", "checkbox": true, "child_list": [] },
            { "param_type": "0", "param_key": "case_name", "param_info": "open-api-新用例-修改", "checkbox": true, "child_list": [] },
            { "param_type": "0", "param_key": "priority", "param_info": "P3", "checkbox": true, "child_list": [] }
        ],
        "url_param": [],
        "restful_param": [],
        "raw": "",
        "script": { "before": "", "after": "" }
    },
    "status_code_verification": {
        "check_status": true,
        "status_code": "200"
    },
    "response_result_verification": {
        "check_status": true,
        "param_match": "jsonPath",
        "match_rule": [
            {
                "param_key": "$.status",
                "param_info": "success",
                "match_rule": "1",
                "check_exist": "1",
                "check_param_type": "0",
                "param_type": "0",
                "param_name": "接口状态",
                "child_list": []
            }
        ]
    },
    "response_time_verification": {
        "check_status": true,
        "project_timeout_setting": "project",
        "timeout_limit": 5000,
        "timeout_limit_type": "totalTime"
    },
    "response_header_verification": {
        "check_status": false,
        "match_rule": [
            {
                "header_name": "Content-Type",
                "header_value": "application/json",
                "check_exist": "1",
                "match_rule": 0
            }
        ]
    },
    "advanced_setting": {
        "request_redirect": 1,
        "check_ssl": 0,
        "send_eo_token": 1,
        "send_nocache_token": 0
    }
}
```

```text
apikit api case add -a 48599404 -b .apikit/api-management/cases/api-case-add.json
apikit api case edit 39819 -b .apikit/api-management/cases/api-case-edit.json
```

## 10. 与场景步骤模板的差异（易错点）

| 项目 | 单接口用例（本页） | 场景步骤（`apikit test case step add`） |
|---|---|---|
| 顶层结构 | 平铺 `case_name`/`case_data`/断言 | 包在 `data{}` 内，另有 `module`、`space_id`/`project_id` 在根级 |
| 用例标识 | `api_id`（add）/`case_id`（edit） | `data.case_id` 必填；`conn_id` 仅 edit |
| 状态码断言 | `status_code` 为**字符串** | `status_code` 为**数字** |
| 变量提取 | **无 `resultParam`**，只能 `script.after` | `resultParam` 元数据 + `script.after` |
| `params[].param_type` | `"0"/"8"/"12"/"13"/"14"/"15"` | `"0"`~`"11"` |
| 步骤级字段 | 无 `step_type`、`delay_time`、`custom_info`、`keep_going`、`retry_setting` | 有 |
