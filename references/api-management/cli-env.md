# API 管理环境与 Host 命令

API 管理环境使用 `apikit env api ...`，CLI 从本地配置读取 `spaceId` 和 `projectId`。生成的环境 JSON 保存在 `.apikit/api-management/environments/`。环境 JSON 的字段及生成规则与自动化测试环境共用 [环境 JSON 模板](../common/environment/env-templates.md)；修改示例见 [环境更新指南](../common/environment/env-update-guide.md)。

## 列表与详情

- `apikit env api list [--json]`：列出当前 API 管理项目的环境；`--json` 输出原始响应，便于读取 `env_id`。
- `apikit env api get <envId>`：输出指定环境详情的原始 JSON，用于查看现有配置或核对修改结果。

## 新增环境

`apikit env api add --body <JSON字符串或文件路径>`

`--body` 可传 JSON 字符串或 UTF-8 JSON 文件路径。按 [共用模板](../common/environment/env-templates.md) 填写环境名称、服务地址、公共请求头、全局参数及需要的脚本。CLI 会用配置中的 `spaceId`、`projectId` 覆盖 body 的 `space_id`、`project_id`。创建成功后保存返回的环境 ID，并用 `list --json` 或 `get` 核对。

```text
apikit env api add --body .apikit/api-management/environments/env.json
```

## 修改环境

`apikit env api update --body <JSON字符串或文件路径> [--update-type incremental|all]`

body 包含 `env_id` 和要修改的字段；`--update-type` 默认为 `incremental`，也可选 `all`。命令行选项优先于 body 中的 `update_type`。CLI 会用配置中的 `spaceId` 覆盖 `space_id`。修改前用 `get` 读取现有配置，修改后再次查询核对。

```text
apikit env api update --body .apikit/api-management/environments/env-update.json --update-type incremental
```

## 删除环境

`apikit env api delete <envId>` 删除指定环境。先用 `list --json` 核对环境 ID。

## 全局 Host

- `apikit env host list -m api --json`：列出 API 模块的全局 Host，读取服务 ID。
- `apikit env host add -m api --protocol <协议> -r <匹配规则>`：创建 API 模块的全局 Host。协议支持 `http`、`websocket`、`socket`、`hsf`、`dubbo`、`grpc`、`tars`。

**当前 CLI 限制**：`env host list/add` 即使指定 `-m api`，目前源码仍使用配置中的 `testProjectId` 作为 `project_id`（`list` 也要求它存在）。因此取得的 Host ID 需核对是否属于预期项目；这一点与 `env api` 命令使用 `projectId` 的行为不同。

## 选择或创建环境

先用 `apikit env api list --json` 查找名称匹配的环境，存在则记录 ID。需要新建时，使用已经提供的 BaseURL/Host、公共 Header、全局参数生成 [环境 JSON](../common/environment/env-templates.md)；仅询问缺失的信息。创建后用列表或详情核对环境 ID，供 `apikit api case execute --env <envId>` 使用。
