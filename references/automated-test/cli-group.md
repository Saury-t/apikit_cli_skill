# 自动化测试分组管理

## 获取用例分组列表

`apikit test group list -b <branchId> -m <type> --json`

- `-b, --branch <id>`：自动化测试分支 ID。
- `-m, --module <type>`：`0` 普通用例，`1` 模板用例；默认 `0`。
- `--json`：输出原始 JSON。

根据当前接口功能与已有分组名称判断关联性。没有相关分组时创建新分组；例如测试“API 列表”，仅有“项目管理”分组时视为无关联。记录目标分组的 ID 与名称。

## 添加用例分组

`apikit test group add <name> -b <branchId> -p <parentId>`

- `<name>`：分组名称。
- `-b, --branch <id>`：分支 ID。
- `-p, --parent <id>`：可选的父分组 ID。

创建后记录返回的分组 ID 与名称。
