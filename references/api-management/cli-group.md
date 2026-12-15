# API 管理分组命令

`apikit api group ...` 管理当前 API 管理项目中的接口分组。CLI 使用本地配置中的 `spaceId` 和 `projectId`；命令默认操作基线，可通过 `-b <branchId>` 指定分支。分组 ID 和父分组 ID 可从 `list --json` 的结果中确认。

## 查看分组

```text
apikit api group list
apikit api group list --json
apikit api group list -b <branchId> --json
```

`list` 获取当前项目、指定分支下的分组列表。需要读取 ID 或用于后续变更时，建议使用 `--json`。

## 新增分组

```text
apikit api group add <name> [-p <parentId>] [-b <branchId>] [--json]
```

| 选项 | 说明 |
|---|---|
| `<name>` | 新分组名称，必填 |
| `-p, --parent <id>` | 父分组 ID；默认 `0`，表示根分组 |
| `-b, --branch <id>` | 分支 ID；默认基线 |
| `--json` | 输出原始 JSON 数据 |

先从分组列表确认父分组 ID；省略 `-p` 时创建根分组。

## 修改分组名称

```text
apikit api group edit <groupId> --name <name> [-b <branchId>] [--json]
```

`--name`（`-n`）为必填项。修改前先用 `list` 确认分组 ID 及所属分支。

## 删除分组

```text
apikit api group delete <groupId> [<groupId> ...] [-b <branchId>] [--json]
```

支持批量删除，ID 可用空格或逗号分隔。删除前通过 `list` 核对项目、分支和目标分组 ID；仅在用户明确要求删除时执行。
