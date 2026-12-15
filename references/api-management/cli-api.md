# 接口管理命令

本页集中说明 API 全局搜索、项目内接口列表、单接口详情和接口新增/修改。API 管理项目 ID 是本地配置中的 `projectId`，不是自动化测试项目的 `testProjectId`；`apikit api list` 使用当前项目配置，`apikit api global` 可跨空间搜索或用 `-P` 指定项目。

## 全局搜索 API

`apikit api global [选项]`

默认跨整个空间搜索。只有用户明确要求限定项目时才传 `-P`；只有用户明确指定分支且同时限定项目时才传 `-b`。项目限定查询未指定分支时搜索基线。`global` 适合先按关键词定位接口，再根据结果确认所属项目与接口 ID；其中 `-b` 接收分支名称，与项目内 `api list` 使用分支 ID 的方式不同。

| 选项 | 说明 |
|---|---|
| `-P, --project <id>` | 仅在用户要求限定项目时传入 API 管理项目 ID；默认省略，省略时搜索整个空间 |
| `-k, --keyword <string>` | 按关键词搜索 |
| `-b, --branch <name>` | 仅在用户指定分支且同时传入 `-P` 时使用；默认省略，项目限定查询未传时使用基线 |
| `-p, --page <num>` | 页码，默认 `1` |
| `-s, --size <num>` | 每页条数，默认 `10` |
| `--show <chars>` | 控制终端展示列：`i` 接口 ID、`m` 方法、`s` 状态、`n` 名称、`p` 路径、`P` 项目名称、`b` 分支 |
| `--json` | 输出原始 JSON 数据 |

```text
apikit api global -k 登录
apikit api global -k 登录 --json
apikit api global -P <projectId> -k 登录 -b <branchName> --json
```

跨项目搜索或需要稳定读取接口 ID、项目归属信息时，使用 `--json` 查看原始响应；`--show` 只控制终端表格列。若要继续获取接口详情，先确认所属 API 管理项目，并确保本地 `projectId` 配置指向该项目，再调用 `apikit api get <apiId> --format swagger`。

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

## 接口新增/修改

`apikit api import -t <type> <文件路径> [其他选项]` 根据本地 Swagger 文件在当前 API 管理项目中新增或修改接口。`-t, --type` 是必填项，目前仅支持 `swagger`；文件须先存在于本地。其他选项均按用户需求和目标范围选择，不要自动补传。可用 `--branch` 指定目标分支，不传则操作基线；按期望的新增与更新范围选择 `--update-type`。当前帮助未标明 `--update-type` 和 `--sync-unique-type` 的默认值。

| 选项 | 说明 |
|---|---|
| `-t, --type <type>` | 导入类型，目前仅 `swagger` |
| `-g, --group <id>` | 目标分组 ID |
| `--add-status <0-9>` | 新增接口的状态 |
| `--update-status <0-9>` | 更新接口的状态 |
| `--update-type <type>` | `increment` 按唯一标识更新已有接口并新增未匹配接口；`import` 仅处理文件中包含的接口；`all` 以文件为准同步整个项目；`onlyNew` 只新增接口、跳过已存在接口 |
| `--sync-unique-type <type>` | 增量更新匹配依据：`swagger_id`（按 `operationId`，缺失时回退到方法加 URL）、`api_url_method`、`api_name` |
| `--existing-api-options <json>` | 更新已有接口时，指定哪些字段由导入文件覆盖 |
| `--is-removed` | 增量更新时，将导入文件中不存在的接口移入回收站。**默认禁止传递；仅当用户明确要求移除这些接口时才传递。** |
| `-b, --branch <id>` | 目标分支 ID |
| `--json` | 输出原始导入响应 |

`--add-status` / `--update-status` 的状态编码：`0` 已发布、`1` 维护中、`2` 已废弃、`3` 待审核、`4` 开发中、`5` 测试中、`6` 联调中、`7` 异常、`8` 设计中、`9` 已完成。这里是**新增/修改参数**的状态编码，不要与接口列表的显示映射混用。

`--existing-api-options` 是 JSON 字符串，用于增量更新时控制是否以 Swagger 数据覆盖已有接口字段。键为 `description`（接口详细说明）、`tag`（标签）、`request_header`（请求头）、`group`（分组），值为布尔值；`true` 表示覆盖该字段。例如：

```text
apikit api import -t swagger .apikit/api-management/swagger/swagger.json --json
apikit api import -t swagger .apikit/api-management/swagger/swagger.json -g <groupId> --update-type increment --sync-unique-type swagger_id --json
apikit api import -t swagger .apikit/api-management/swagger/swagger.json --existing-api-options '{"description":true,"tag":false,"request_header":true,"group":true}' --json
apikit api import -t swagger .apikit/api-management/swagger/swagger.json -b <branchId> --update-type onlyNew --json
```

命令执行后读取响应；若返回校验错误明细，应先修正 Swagger 文件再重试。要确认新增或更新的接口，可检查原始响应，并用本页的 `apikit api list --json` 按关键字、分支等条件查询核验。

**参数使用规则**：默认生成的命令不得包含 `--is-removed`。只有用户明确要求将 Swagger 文件中不存在的接口移入回收站时，才添加该参数；不能仅凭“导入”“更新”或“同步接口”等笼统表述推断用户要移除接口。使用 `--update-type all` 前也应确认其同步范围，因为它会以导入文件为准同步整个项目。
