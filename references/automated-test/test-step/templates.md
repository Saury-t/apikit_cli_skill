# Apikit 自动化测试用例模板（新增与编辑）

本文件定义了导入和编辑自动化测试步骤时所需的 JSON 格式及字段说明。

## 1. 核心 JSON 结构

```json
{
    "data": {
        "case_id": 0, 
        "case_data": {
            "headers": [
                { "header_name": "Content-Type", "header_value": "application/json", "checkbox": true }
            ],
            "restful_param": [],
            "url_param": [],
            "url": "",
            "params": [
                {
                    "param_type": "0",
                    "param_key": "example_key",
                    "param_info": "example_value",
                    "checkbox": true
                }
            ],
            "api_request_type": "1",
            "script": {
                "before": "",
                "after": ""
            },
            "keep_going": true,
            "message_encoding": "utf-8",
            "request_type": "2"
        },
        "status_code_verification": {
            "check_status": true,
            "status_code": 200
        },
        "response_result_verification": {
            "check_status": false,
            "param_match": "jsonPath",
            "json_result_verification": {
                "result_type": "object",
                "match_rule": "allElement"
            },
            "match_rule": [
                {
                    "param_key": "",
                    "param_info": "",
                    "match_rule": "",
                    "check_exist": "",
                    "check_param_type": "",
                    "param_type": "",
                    "child_list": [""]
                }
            ]
        },
        "response_time_verification": {
            "check_status": false,
            "project_timeout_setting": "customize",
            "timeout_limit": "5000",
            "timeout_limit_type": "totalTime"
        },
        "api_name": "",
        "api_url": "https://api.example.com/path",
        "resultParam": [
            {
                "param_key": "last_group_id",
                "param_info": "参数描述",
                "param_path": "$.data.id",
                "check_exist": "1",
                "match_rule": "0",
                "param_type": "0"
            }
        ],
        "response_header": [
            { 
                "header_name": "Content-Type",
                "param_name": ""
            }
        ],
        "response_header_verification": {
            "check_status": false,
            "match_rule": [
                {
                    "header_name": "Content-Type",
                    "header_value":"",
                    "check_exist": "1",
                    "match_rule": "0"
                }
            ]
        },
        "judge_setting": 1,
        "result_param_json_type": "object",
        "result_param_type": "jsonPath",
        "case_code": "",
        "custom_info": "步骤说明",
        "advanced_setting": {
            "request_redirect": 1,
            "check_ssl": 0,
            "sende_eo_token": 1,
            "send_nocache_token": 0
        },
        "retry_setting": {
            "enable": false,
            "times": 0,
            "interval": 0
        },
        "delay_time": 500,
        "step_type": 0,
        "api_protocol": 0
    },
    "space_id": "",
    "project_id": "",
    "module": 0
}
```

## 2. 新增 vs 编辑：字段差异

| 场景 | conn_id | case_id | 说明 |
|------|---------|---------|------|
| **新增步骤** (`step-add`) | **不传递**，从 JSON 中移除 | 必填，目标用例 ID | 创建新步骤 |
| **编辑步骤** (`case edit`) | **必填**，从 `survey` 报告中获取 | 必填，所属用例 ID | 覆盖现有步骤配置 |

编辑时的额外注意事项：
- **全量覆盖**：`edit` 命令使用提供的 JSON 覆盖原有步骤配置，应保留不需要修改的原始字段值。
- 编辑命令格式：`apikit test case edit --case-id <caseId> --conn-id <connId> --body <json_file_path>`

## 3. 详细字段说明

### A. 基础元数据 (Root & Data Level)
- **space_id / project_id**: **[强制必填]** 值留空 `""`，由 CLI 处理。
- **data.case_id**: **[强制必填]** 该步骤所属的场景用例 ID。
- **data.conn_id**: **[仅编辑时必填]** 目标步骤的唯一 ID，从 `apikit test report survey` 返回结果中获取。
- **data.api_name**: 步骤名称（在测试报告中显示）。
- **data.step_type**: 步骤类型（`0`: API 请求, `1`: 脚本）。
- **data.case_code**: 当 `step_type` 为 `1` 时，填写脚本代码内容。
- **data.custom_info**: 步骤的说明内容。
- **data.api_protocol**: 接口协议（`0`: http, `1`: https）。
- **data.delay_time**: 步骤执行前的等待时间（ms）。
- **module**: 区分普通用例 (`0`) 和模板用例 (`1`)。

### B. 请求配置 (data.case_data)
- **api_url / url**: **[必填]** 完整请求路径，包含 REST 参数和 query 参数。
  - **REST 参数处理**：从 Swagger 的 `parameters[in=path]` 提取，拼接到 URL 路径中。格式：`/api/users/{userId}/orders/{orderId}`；若参数值来自上游步骤，使用 `{{变量名}}`：`/api/users/{{userId}}/orders/{{orderId}}`
  - **Query 参数处理**：从 Swagger 的 `parameters[in=query]` 提取，拼接到 URL 末尾。格式：`/api/users?page=1&size=10`；若参数值来自上游步骤，使用 `{{变量名}}`：`/api/orders?userId={{userId}}`
- **restful_param**: 从 Swagger 提取的 REST 路径参数数组（元数据记录，URL 中已拼接）。
- **url_param**: 从 Swagger 提取的 query 参数数组（元数据记录，URL 中已拼接）。
- **api_request_type**: 请求方法（枚举见 `templates-rules.md`）。
- **headers**: **[强制要求]** 必须根据接口定义如实生成。
- **params**: 请求体内容。
- **request_type**: **[核心必填]** 请求体类型（枚举见 `templates-rules.md`）。**必须根据接口定义如实填写，严禁盲目使用默认值。**
- **keep_going**: 失败后是否继续执行后续步骤（`true`/`false`）。

### C. 变量提取 (Variable Extraction)
- **强制脚本提取**：**[最高优先级]** 凡涉及变量提取，必须在 `data.case_data.script.after` 中编写后置脚本。严禁仅依赖 `resultParam` 字段。脚本编写参考 [Eolink 脚本规范](eolink-script-rules.md)。
- **resultParam**: **[辅助字段]** 仅作为元数据参考，不可替代后置脚本。
    - **param_key**: 变量名。
    - **param_path**: 提取表达式（如 JSONPath `$.data.id`）。
    - **check_exist**: 是否必填（`1` 是，`0` 否）。
    - **param_type**: 变量类型（枚举见 `templates-rules.md`）。
- **result_param_type**: 参数提取方式（`jsonPath`, `xpath`, `json`, `xml`, `raw`, `binary`）。**[大小写敏感]**
- **result_param_json_type**: 提取结果的 JSON 类型（`object`, `array`）。
- **response_header**: 从返回头 (Header) 中提取数据并存入变量。

### D. 校验规则 (Verification)
- **status_code_verification**: 校验 HTTP 状态码。
- **response_result_verification**: 校验返回体内容。
    - **param_match**: 匹配模式。**[强制必填]**，可选值：`json`, `xml`, `totalMatch`, `regexMatch`, `jsonPath`, `xPath`。
- **response_time_verification**: **[可选]** 默认不生成。
- **response_header_verification**: **[可选]** 默认不生成。
- **judge_setting**: 当某一校验规则判断为失败时，依然判断其余规则（`1` 是，`0` 否）。

### E. 高级设置与重试 (Advanced & Retry)
- **advanced_setting**: **[可选]** 默认不生成。
    - **request_redirect**: 自动跟随重定向（`0` 否, `1` 是）。
    - **check_ssl**: 验证 SSL 证书（`0` 否, `1` 是）。
    - **sende_eo_token**: 发送 Eolink Token 头部（`0` 否, `1` 是）。
    - **send_nocache_token**: 发送 no-cache 头部（`0` 否, `1` 是）。
- **retry_setting**: **[可选]** 默认不生成。
    - **enable**: 是否开启失败重试（`true`/`false`）。
    - **times**: 重试次数。**[限制]** `[1, 50]`。
    - **interval**: 重试间隔（ms）。**[限制]** `[1000, 600000]`。
