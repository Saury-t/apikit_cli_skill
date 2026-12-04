# 接口管理命令

本页集中说明 API 接口列表、单接口详情和 Swagger 导入。CLI 使用本地配置中的 `spaceId`、`projectId`；列表还需要 `baseUrl`。这里的项目 ID 是 API 管理项目的 `projectId`，不是自动化测试项目的 `testProjectId`。

## 获取接口列表

`apikit api list [选项]`

| 选项 | 说明 |
|---|---|
| `-k, --keyword <文字>` | 按关键字搜索 |
| `-g, --group <id>` | 按分组 ID 筛选 |
| `-b, --branch <id>` | 查询指定分支 |
| `-v, --version <id>` | 查询指定项目版本 |
| `-p, --page <页码>` | 页码，默认 `1` |
| `-s, --size <条数>` | 每页条数，默认 `10` |
| `--show <列字符>` | 控制终端表格列 |
| `--json` | 输出当前页原始 JSON，并结束交互式翻页 |

`--show` 支持：`i` ID、`m` 方法、`s` 状态、`c` 创建人、`u` 更新者、`C` 创建时间、`U` 更新时间、`n` 名称、`p` 路径。`--show ims` 仅显示 ID、方法、状态。未传 `--json` 时，CLI 以表格展示并支持按键翻页；需要稳定读取接口 ID 或处理多页数据时，使用 `--json` 并显式传 `--page`、`--size`。

```text
apikit api list --json
apikit api list -k 登录 --page 1 --size 50 --json
apikit api list -b <branchId> --show imnp
```

JSON 列表通常在 `data.items`，总数在 `data.paginator.total`；CLI 也兼容顶层 `items` 或数组形式。每条接口常用 `api_id`、`api_name`、`api_uri`、`api_request_type`、`api_status`。从列表取 `api_id` 后获取详情。方法编码 `0` POST、`1` GET、`2` PUT、`3` DELETE、`4` HEAD、`5` OPTIONS、`6` PATCH；状态编码以实际返回为准，CLI 表格映射为 `0` 已发布、`1` 设计中、`2` 待审核、`3` 测试中、`4` 异常、`5` 已废弃、`6` 待发布、`7` 开发中。

## 获取接口详情

**必须使用 Swagger 格式**：

```text
apikit api get <apiId> --format swagger
```

`<apiId>` 来自接口列表或导入结果。CLI 的默认格式是 `eolink`，所以调用此命令时必须显式传入 `--format swagger`，不能省略。命令输出该**单个接口**的 Swagger JSON 内容；若服务端没有返回可解析的内容，CLI 会输出原始内容或响应以便排查。此命令没有 `--json` 选项。展示给用户时可按接口名称、方法与路径、请求参数、请求体、响应定义组织成 Markdown，字段以实际 Swagger 内容为准。

## 导入 Swagger 接口

`apikit api import <文件路径> [选项]` 将本地 Swagger 文件导入当前 API 管理项目。目前 `--type` 仅支持 `swagger`。文件须先存在于本地；可用 `--branch` 指定目标分支，不传则导入基线。

| 选项 | 说明 |
|---|---|
| `-t, --type <type>` | 导入类型，目前仅 `swagger` |
| `-g, --group <id>` | 目标分组 ID |
| `--add-status <0-9>` | 新增接口的状态 |
| `--update-status <0-9>` | 更新接口的状态 |
| `--update-type <type>` | `increment` 增量更新（默认）；`import` 仅处理文件内接口；`all` 以文件同步整个项目；`onlyNew` 仅新增、跳过已有接口 |
| `--sync-unique-type <type>` | 增量匹配依据：`swagger_id`（默认，按 `operationId`，缺失时回退到方法加 URL）、`api_url_method`、`api_name` |
| `--existing-api-options <json>` | 更新已有接口时，指定哪些字段由导入文件覆盖 |
| `--is-removed` | 增量更新时，将导入文件中不存在的接口移入回收站。**默认禁止传递；仅当用户明确要求移除这些接口时才传递。** |
| `-b, --branch <id>` | 目标分支 ID |
| `--json` | 输出原始导入响应 |

`--add-status` / `--update-status` 的状态编码：`0` 已发布、`1` 维护中、`2` 已废弃、`3` 待审核、`4` 开发中、`5` 测试中、`6` 联调中、`7` 异常、`8` 设计中、`9` 已完成。这里是**导入参数**的状态编码，不要与接口列表的显示映射混用。

`--existing-api-options` 是 JSON 字符串，键为 `description`（接口详细说明）、`tag`（标签）、`request_header`（请求头）、`group`（分组），值为布尔值；`true` 表示用导入数据覆盖该字段。例如：

```text
apikit api import ./swagger.json --json
apikit api import ./swagger.json -g <groupId> --update-type increment --sync-unique-type swagger_id --json
apikit api import ./swagger.json --existing-api-options '{"description":true,"tag":false,"request_header":true,"group":true}' --json
apikit api import ./swagger.json -b <branchId> --update-type onlyNew --json
```

导入后读取响应；若返回校验错误明细，应先修正 Swagger 文件再重试。要确定新增或更新的接口 ID，可检查原始响应并用本页的 `apikit api list --json` 与关键字、分支等筛选核对。

**参数使用规则**：默认生成的导入命令不得包含 `--is-removed`。只有用户明确要求将 Swagger 文件中不存在的接口移入回收站时，才添加该参数；不能仅凭“导入”“更新”或“同步接口”等笼统表述推断用户要移除接口。使用 `--update-type all` 前也应确认其同步范围，因为它会以导入文件为准同步整个项目。
