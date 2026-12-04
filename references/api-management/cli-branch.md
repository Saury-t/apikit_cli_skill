# API 管理分支命令

`apikit api branch ...` 操作当前 API 管理项目分支。CLI 从配置读取 `spaceId`、`projectId`；这里的分支与 `apikit test branch ...` 的自动化测试分支不同。

## 查看分支

| 命令 | 用途 |
|---|---|
| `apikit api branch list [-p <页码>] [-s <条数>] [--json]` | 分页列出分支；默认第 `1` 页、每页 `20` 条 |
| `apikit api branch active [--json]` | 列出尚未合并、可编辑的活跃分支 |

列表中记录分支 ID 与名称。需要在分支中查询或导入接口时，分别传给 `apikit api list -b <branchId>` 或 `apikit api import <文件> -b <branchId>`。

## 创建分支

`apikit api branch add <名称> --version <projectVersionId> [--json]`

`--version` 是分支依托的项目版本 ID，CLI 实际执行时要求提供；可从 [项目版本列表](cli-version.md) 查得。创建成功后记录返回的分支 ID。

## 对比和合并

| 命令 | 用途 |
|---|---|
| `apikit api branch compare <branchId> [--json]` | 查看该分支相对基线的变更 API 列表；变更类型 `1` 新增、`2` 修改、`3` 删除 |
| `apikit api branch merge <branchId> [-t 1|3] [--json]` | 合并分支；`1` 覆盖（默认），`3` 增量 |

合并前可先运行 `compare` 查看变更，再根据需要选合并类型。

## 删除分支

`apikit api branch delete <branchId> [--json]` 删除指定分支。先用 `list` 或 `active` 核对分支 ID。
