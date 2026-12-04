# 自动化测试分支管理

## 列出分支

`apikit test branch list --json` 获取分支列表；`--json` 输出原始 JSON。

选择分支时，先根据用户描述匹配。若无描述，默认使用现有分支；若仍无法确定，询问用户。若没有分支，创建新分支。记录选定分支的 ID 与名称，供后续命令使用。

## 添加分支

`apikit test branch add <name> --type <type>`

- `<name>`：仅允许英文字母、数字和连字符 `-`，例如 `test-branch-1`、`api-test`、`feature123`。不允许中文、空格或其他符号；不符合规则时请用户提供合规名称。
- `--type`：`0` 全量创建，`1` 空分支；默认 `1`。

创建后记录返回的分支 ID 与名称。

## 删除分支

`apikit test branch del <id>` 删除指定 ID 的自动化测试分支。
