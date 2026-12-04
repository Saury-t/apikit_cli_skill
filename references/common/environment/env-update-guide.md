# Apikit 环境修改指南（API 管理与自动化测试共用）

以下 JSON 字段和增量更新规则适用于 `apikit env api update` 与 `apikit env test update`。API 管理环境使用配置中的 `projectId`，自动化测试环境使用 `testProjectId`；完整结构见 [环境 JSON 模板](env-templates.md)。

## 修改环境 vs 创建新环境

- **修改环境**：API 管理用 `apikit env api update`，自动化测试用 `apikit env test update`
- **创建新环境**：API 管理用 `apikit env api add`，自动化测试用 `apikit env test add`

## 增量更新的正确理解

### 什么是增量更新（incremental）？
- **只覆盖指定的字段**，保留环境中其他已有的配置
- 例如：环境中已有 `header`、`global_param`、`http.services`，但你只修改 `header` → 其他配置不变

### 为什么用增量更新而不是全量更新？
1. **安全**：不会误删或覆盖其他已有配置
2. **高效**：只需要传输需要修改的字段，减少出错
3. **可追踪**：修改前后对比清晰，易于定位问题

### 如何构造增量更新的 JSON？

**示例 1：只修改 Header**
```json
{
    "env_id": "<env_id>",
    "update_type": "incremental",
    "header": [
        {
            "header_name": "Authorization",
            "header_value": "Bearer {{token}}"
        }
    ]
}
```
结果：只更新 header，其他配置（如 global_param、http.services）保持不变。

**示例 2：只修改全局变量**
```json
{
    "env_id": "<env_id>",
    "update_type": "incremental",
    "global_param": [
        {
            "param_key": "spaceKey",
            "param_value": "correct_space_key"
        }
    ]
}
```
结果：只更新 global_param，其他配置保持不变。

**示例 3：修改 Host 地址**
```json
{
    "env_id": "<env_id>",
    "update_type": "incremental",
    "http": {
        "services": [
            {
                "id": "<host_id>",
                "host": "https://api-correct.example.com",
                "ip": ""
            }
        ],
        "show": true
    }
}
```

## 常见修复场景

### 场景 1：Header Missing（缺少认证头）
**问题现象**：报告显示 `Authorization Header Missing`
**修复方案**：
```json
{
    "env_id": "<当前环境ID>",
    "update_type": "incremental",
    "header": [
        {
            "header_name": "Authorization",
            "header_value": "Bearer {{authToken}}"
        }
    ]
}
```

### 场景 2：参数值错误（如 spaceKey）
**问题现象**：报告显示 `spaceKey format error` 或参数未被正确替换
**修复方案**：
```json
{
    "env_id": "<当前环境ID>",
    "update_type": "incremental",
    "global_param": [
        {
            "param_key": "spaceKey",
            "param_value": "correct_space_key_value"
        }
    ]
}
```

### 场景 3：Host 地址错误
**问题现象**：报告显示 `Connection refused` 或 `Host unreachable`
**修复方案**：
```json
{
    "env_id": "<当前环境ID>",
    "update_type": "incremental",
    "http": {
        "services": [
            {
                "id": "<正确的host_id>",
                "host": "https://correct-api-host.com",
                "ip": ""
            }
        ],
        "show": true
    }
}
```

## 修改命令执行

```bash
apikit env test update --body <json_file> --update-type incremental
apikit env api update --body <json_file> --update-type incremental
```

**参数说明**：
- `--body <json_file>`：修改 JSON 文件路径（包含 `env_id` 和要修改的字段；命令行 `--update-type` 会设置更新方式）
- `--update-type incremental`：增量更新模式（默认值，可省略）

## 修改后验证

修改完成后，用对应模块的 `apikit env test get <envId>` 或 `apikit env api get <envId>` 核对环境配置；需要验证测试结果时重新执行相关用例。
