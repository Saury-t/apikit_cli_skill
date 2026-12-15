# API 管理项目的单接口测试用例命令

`apikit api case ...` 管理 API 管理项目中的**单接口测试用例**。CLI 使用本地配置中的 `spaceId`、`projectId`；自动化测试项目的场景用例使用另一组 `apikit test case ...` 命令。下文按 `apikit api case --help` 的顺序说明八条命令。

常用 ID 来源：`apiId` 通过 [接口管理命令](cli-api.md) 的 `apikit api global` 按关键词搜索并从结果中获取；`caseId` 从本页的 `list` 或 `add` 返回结果获取；`envId` 从 [API 环境命令](cli-env.md) 的 `apikit env api list --json` 获取；`reportId` 从 `execute` 或 `execute-all` 的 `report_id` 获取。

## 1. `get`：获取测试用例详情

```text
apikit api case get <caseId>
```

`<caseId>` 是用例 ID。命令直接输出该用例的原始 JSON，**没有 `--json` 选项**。读取已有用例配置、准备编辑 body 或核对编辑结果时使用。

```text
apikit api case get 12337
```

## 2. `list`：获取指定 API 的用例列表

```text
apikit api case list <apiId> [--priority <P0-P9>] [--tags <标签1,标签2>]
```

| 参数 | 用途 |
|---|---|
| `<apiId>` | 所属接口 ID，位置参数 |
| `-p, --priority <P0-P9>` | 按优先级筛选 |
| `-g, --tags <tags>` | 按标签筛选，多个标签用逗号分隔 |

命令直接输出原始 JSON，**没有 `--json` 选项**。从结果中读取要查看、编辑或删除的用例 ID。筛选项不需要时省略。

```text
apikit api case list 175968
apikit api case list 175968 --priority P0
apikit api case list 175968 --tags 123,456
```

## 3. `edit`：编辑已有用例

```text
apikit api case edit <caseId> -b <JSON字符串或文件路径>
```

body 结构与新增共用 [用例 JSON 模板与生成规则](case-templates.md)；`case_id` 由位置参数指定，且为**覆盖式更新**，需先 `get` 读取原用例并回填要保留的字段。

`<caseId>` 指定目标用例；`-b, --body` 提供修改后的 JSON。CLI 会用本地配置覆盖 body 中的 `space_id`、`project_id`，并用位置参数覆盖 `case_id`。复杂 body 建议写入 UTF-8 文件，避免终端转义问题。

先用 `get <caseId>` 读取现有用例，按需要构造编辑 body；不要将查询响应的外层结构直接当作编辑请求。CLI 帮助给出的简短修改示例为：

```json
{
  "case_name": "新名称",
  "priority": "P1"
}
```

```text
apikit api case edit 12337 -b .apikit/api-management/cases/case-edit.json
```

命令成功时输出接口响应。编辑后再用 `get <caseId>` 核对；具体可编辑字段以平台返回的用例结构和接口校验结果为准。

## 4. `add`：新增用例

```text
apikit api case add -a <apiId> -b <JSON字符串或文件路径>
```

| 参数 | 用途 |
|---|---|
| `-a, --api <apiId>` | 所属接口 ID；CLI 执行时要求提供 |
| `-b, --body <json_string_or_file>` | 用例配置 JSON 字符串或 UTF-8 文件路径；CLI 执行时要求提供 |

body 完整结构、字段枚举、断言写法、变量提取脚本与示例见 [用例 JSON 模板与生成规则](case-templates.md)。

CLI 会用本地配置覆盖 body 中的 `space_id`、`project_id`，并用 `-a` 覆盖 `api_id`。CLI 帮助展示的基本字段如下；这只是**命令传参示例**，其他用例配置应按实际接口测试需求和平台结构填写，不能把此示例当成完整用例模板。

```json
{
  "case_name": "正常请求",
  "priority": "P0"
}
```

```text
apikit api case add -a 175968 -b .apikit/api-management/cases/case-add.json
```

新增成功后，从返回 JSON 读取新用例 ID；如返回内容未给出 ID，可用 `list <apiId>` 查找并核对，再用 `get <caseId>` 查看详情。

## 5. `delete`：批量删除用例

```text
apikit api case delete -a <apiId> -c <caseId1,caseId2>
apikit api case delete -a <apiId> --tags <标签1,标签2>
```

| 参数 | 用途 |
|---|---|
| `-a, --api <apiId>` | 所属接口 ID；必传 |
| `-c, --case-ids <ids>` | 按用例 ID 删除，多个 ID 用逗号分隔 |
| `-g, --tags <tags>` | 按标签删除，多个标签用逗号分隔 |

`--case-ids` 和 `--tags` 至少传一项。按标签删除可能覆盖多条用例，先用 `list <apiId> --tags <标签>` 查看匹配范围。CLI 将 ID 或标签拆分为数组后提交删除请求，成功时输出接口响应。

## 6. `execute-all`：执行项目范围内的用例

```text
apikit api case execute-all [选项]
```

| 选项 | 用途 |
|---|---|
| `-e, --email <email>` | 报告接收邮箱 |
| `--env <envId>` | 执行环境 ID |
| `--group <groupId>` | 按 API 分组筛选 |
| `--api-tag <tag>` | 按 API 标签筛选 |
| `--case-tags <tags>` | 按用例标签筛选，多个用逗号分隔 |
| `--customize-search <json>` | 自定义搜索条件 JSON 字符串；CLI 将字符串传给服务端 |
| `--plan-ids <ids>` | 测试计划 ID |
| `--branch <branchId>` | 分支 ID |

不传筛选项时，命令按项目范围执行。若只需一个接口，使用下面的 `execute -a <apiId>`。成功返回 `report_id`，保存后用第 8 节的 `report` 获取详情。

```text
apikit api case execute-all --env <envId> --branch <branchId>
apikit api case execute-all --group <groupId> --case-tags smoke
```

## 7. `execute`：执行指定 API 的用例

```text
apikit api case execute -a <apiId> [--env <envId>] [--case-tags <标签1,标签2>] [-e <邮箱>]
```

| 选项 | 用途 |
|---|---|
| `-a, --api <apiId>` | 指定 API ID；CLI 执行时要求提供 |
| `--env <envId>` | 执行环境 ID，如果用户明确要求使用，见 [API 环境命令](cli-env.md) |
| `--case-tags <tags>` | 仅执行匹配标签的用例，多个用逗号分隔 |
| `-e, --email <email>` | 报告接收邮箱 |

该命令执行指定 API 下符合条件的**所有用例**，没有直接按单个 `caseId` 执行的选项。成功返回 `report_id`。

```text
apikit api case execute -a 175968
apikit api case execute -a 175968 --env <envId> --case-tags smoke
```

## 8. `report`：获取 API 用例执行报告

```text
apikit api case report <reportId> [--json]
```

`<reportId>` 是 `execute` 或 `execute-all` 返回的报告 ID。默认输出报告状态、API 总数、成功/失败数、耗时、各 API 执行结果以及失败或未执行用例的摘要。`--json` 输出原始响应，适合进一步分析。

原始 JSON 的字段会随版本、报告类型和执行结果变化，按实际存在字段读取，兼容 `total_case_num`/`total_num`、`success_case_num`/`success_num`、`error_case_num`/`error_num` 等别名；不要因缺少可选字段判定报告无效。用例名称可优先读 `case_name`，缺失时回退到 `general.name`。报告结论、断言、请求/响应及可选脚本信息的整理规则见[报告 Markdown 模板](report-template.md)。执行查询后默认将易读报告写入项目根目录 `.apikit/api-management/reports/api-case-report-<reportId>.md`；用户明确要求不保存或指定其他路径时遵循用户要求。避免覆盖已存在文件，并对令牌、密码、密钥等敏感值脱敏。该命令只需配置中的 `projectId`。

报告中的“通过”只表示已配置的断言通过。分析任务要求的业务结果或接口契约时，还应核对实际响应中的业务码、关键字段与已知测试依据；若断言未覆盖这些条件，区分“平台通过”和“业务结果未验证或不符”。

```text
apikit api case report <reportId>
apikit api case report <reportId> --json
```
