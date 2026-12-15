# 自动化测试环境与 Host 命令

本文件仅说明自动化测试项目，环境命令使用 `apikit env test ...`，对应配置中的 `testProjectId`。生成的环境 JSON 保存在 `.apikit/automated-test/environments/`。

## `apikit env test list` / `get`

- `apikit env test list --json`：读取当前自动化测试项目的环境列表。`-p, --project <id>` 可指定项目；不传时 CLI 读取配置中的 `testProjectId`。`--json` 输出原始返回。
- `apikit env test get <envId>`：读取指定环境详情，用于查看配置或核对修改结果。

## `apikit env host list` / `add`

- `apikit env host list -m test --json`：列出自动化测试模块的全局 Host，取得所需服务 ID。`-m, --module` 可取 `space`、`api`、`test`。
- `apikit env host add -m test --protocol <protocol> -r <rule>`：创建全局 Host。`--protocol` 支持 `http`、`websocket`、`socket`、`hsf`、`dubbo`、`grpc`、`tars`；`-r, --rule` 为匹配规则。当前 CLI 没有源说明中的 `-P` 短选项。

## `apikit env test add`

`apikit env test add --body <json字符串或文件>` 创建环境。CLI 从本地配置填充 `space_id` 和 `project_id`，其中项目 ID 取自 `testProjectId`；body 至少需有环境名称，其他服务、Header、参数与脚本字段见 [环境 JSON 模板](../common/environment/env-templates.md)。复杂 body 宜写入 UTF-8 JSON 文件。

## `apikit env test update`

`apikit env test update --body <json字符串或文件> --update-type incremental` 修改环境。body 指定 `env_id` 和要改的字段，示例见 [环境更新模板](../common/environment/env-update-guide.md)；`--update-type` 可取 `incremental` 或 `all`，默认 `incremental`。CLI 会填入配置中的 `space_id`。修改后用 `apikit env test get <envId>` 核对。当前 CLI 没有源说明中的 `-b`、`-u` 短选项。

## 选择或创建环境

先运行 `apikit env test list --json`。若有名称匹配的环境，记录环境 ID 并使用。若没有匹配项，运行 `apikit env host list -m test --json` 查找所需服务 Host ID；需要新 Host 时用 `apikit env host add` 创建并记录 ID。

生成 [环境 JSON 模板](../common/environment/env-templates.md) 时，将文件保存到 `.apikit/automated-test/environments/`；优先使用用户已提供的 BaseURL 或 Host 地址、公共请求头（例如 Authorization、Token、Content-Type）及全局参数（例如 spaceKey、projectId、apiKey）。只询问缺失或不确定的配置。随后用 `apikit env test add --body <json文件>` 创建，并重新运行 `apikit env test list --json` 核对名称与 ID。保存所选或新建环境的 ID，供执行测试时引用。
