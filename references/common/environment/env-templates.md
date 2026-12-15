# Apikit 环境配置模板（API 管理与自动化测试共用）

两类环境使用相同的 JSON 结构与生成规则：API 管理命令为 `apikit env api ...`，项目配置取 `projectId`；自动化测试命令为 `apikit env test ...`，项目配置取 `testProjectId`。创建时 CLI 自动填充 `space_id` 和 `project_id`。API 模块的全局 Host 行为差异见 [API 环境命令](../../api-management/cli-env.md)。生成的环境 JSON 按类型分别保存到 `.apikit/api-management/environments/` 或 `.apikit/automated-test/environments/`。

## 1. 新增 vs 更新：操作差异

| 场景 | 命令 | 必填字段 | 可选字段 | 说明 |
|------|------|---------|---------|------|
| **新增 API 环境** | `apikit env api add --body <文件>` | `space_id`, `project_id`, `env_name` | 其他配置字段 | 创建 API 管理环境 |
| **新增测试环境** | `apikit env test add --body <文件>` | `space_id`, `project_id`, `env_name` | 其他配置字段 | 创建自动化测试环境 |
| **修改 API 环境** | `apikit env api update --body <文件> --update-type incremental` | `env_id`, `update_type` | 要修改的配置字段 | 修改 API 管理环境 |
| **修改测试环境** | `apikit env test update --body <文件> --update-type incremental` | `env_id`, `update_type` | 要修改的配置字段 | 修改自动化测试环境 |

**关键差异**：
- **新增时**：传递 `space_id` / `project_id`（值留空 `""`），不传 `env_id`，`host` 禁止写入内容，如无特殊协议要求请使用 http.services.host。
- **修改时**：传递 `env_id`（从对应模块的 `env api list --json` 或 `env test list --json` 获取），传递 `update_type`（`incremental` 或 `all`），不需要 `space_id` / `project_id`

## 2. 完整环境配置 JSON 结构

```json
{
    "space_id": "",
    "project_id": "",
    "env_name": "<env_name>",
    "env_desc": "<env_desc>",
    "host": "",
    "header": [
        {
            "header_name": "<header_name>",
            "header_value": "<header_value>"
        }
    ],
    "body_formdata": [
        {
            "param_key": "<param_key>",
            "param_value": "<param_value>"
        }
    ],
    "query": [
        {
            "param_key": "<param_key>",
            "param_value": "<param_value>"
        }
    ],
    "global_param": [
        {
            "param_key": "<param_key>",
            "param_value": "<param_value>"
        }
    ],
    "http": {
        "services": [
            {
                "id": "<host_id>",
                "host": "<host_address>",
                "ip": "<resolved_ip>"
            }
        ],
        "show": true
    },
    "before_inject": "",
    "after_inject": "",
    "global_before_process": "",
    "global_after_process": ""
}
```

**协议模板（http / websocket）**：

```json
{
    "services": [
        {
            "id": "<host_id>",
            "host": "<host_address>",
            "ip": "<resolved_ip>"
        }
    ],
    "show": true,
    "beforeInject": "",
    "afterInject": "",
    "frontURI": ""
}
```

修改已有环境的 body 示例（只包含要改的字段）：

```json
{
    "env_id": "<env_id>",
    "update_type": "incremental",
    "env_name": "<new_env_name>"
}
```

`rpc` 可使用 `services`、`show`、`frontURI`；无需生成 `beforeInject`、`afterInject`。

## 3. 字段说明

| 字段 | 新增 | 修改 | 说明 |
|------|------|------|------|
| `space_id` | 强制 | 不传 | 值留空 `""`，由 CLI 自动填充 |
| `project_id` | 强制 | 不传 | 值留空 `""`，由 CLI 自动填充 |
| `env_id` | 不传 | 强制 | 环境 ID，从对应模块的 `apikit env api list --json` 或 `apikit env test list --json` 获取 |
| `update_type` | 不传 | 强制 | 更新方式：`incremental`（增量更新，仅修改传入字段）或 `all`（全量更新，替换整个环境） |
| `env_name` | 必填 | 按需 | 环境名称 |
| `env_desc` | 可选 | 按需 | 环境描述 |
| `host` | 按需 | 按需 | 前置 URI，不推荐，请使用 http.services |
| `header` | 按需 | 按需 | 环境级公共请求头 |
| `body_formdata` | 按需 | 按需 | 环境级公共 form-data 参数 |
| `query` | 按需 | 按需 | 环境级公共 query 参数 |
| `global_param` | 按需 | 按需 | 环境级全局变量 |
| `http.services.id` | 必填 | 按需 | 从对应模块的 `apikit env host list -m api --json` 或 `-m test --json` 返回的服务 ID 获取；API 模块需留意 [Host 限制](../../api-management/cli-env.md) |
| `http.services.host` | 必填 | 按需 | 服务 Host 地址 |
| `http.services.ip` | 可选 | 按需 | 服务解析 IP |
| `http.show` | 必填 | 按需 | 当协议包含服务信息时设为 `true` |
| `before_inject` / `after_inject` | 按需 | 按需 | http 前置/后置脚本 |
| `global_before_process` / `global_after_process` | 按需 | 按需 | 全局前置/后置脚本 |
| `socket` / `websocket` | 按需 | 按需 | 与 http 结构相同，额外含 `beforeInject`、`afterInject`、`frontURI` |
| `rpc` | 按需 | 按需 | 含 `services`、`show`、`frontURI` |

## 4. 生成规则

### A. 按需生成原则 (Strictly On-Demand)
除了必填字段外，其他字段若用户未提供或测试方案中未提及，**严禁生成**，必须从 JSON 中彻底移除。

### B. 协议互斥
选择某种协议（如 `http`）进行配置时，其他未使用的协议字段（如 `socket`、`websocket`、`rpc`）必须彻底移除，不得保留空对象。

