# API 管理项目版本命令

`apikit api version ...` 操作当前 API 管理项目版本。CLI 从配置读取 `spaceId`、`projectId`；版本 ID 可从列表的 `project_version_id` 获取。

## 查看版本

`apikit api version list [--json]` 获取版本列表。普通输出包含 ID、版本号、状态、API 数、备注、创建人和创建时间；`--json` 输出原始响应。查指定版本中的接口可用 `apikit api list -v <versionId> --json`。

## 创建和修改

```text
apikit api version add --num <版本号> [--remark <备注>] [--json]
apikit api version update <versionId> --remark <备注> [--json]
```

`--num` 创建时必传，版本号仅由数字、小写字母、点、连字符和下划线组成。更新命令目前修改备注，`--remark` 必传。创建成功时保存返回的 `project_version_id`。

## 对比版本

`apikit api version compare --id <当前版本ID> --compare-project-id <对比项目ID> --compare-id <对比版本ID> [--json]`

三个 ID 选项均需提供。普通输出显示差异接口及变更状态；`--json` 输出原始响应。

## 删除版本

`apikit api version delete <versionId> [--json]` 删除指定版本。先用 `list` 确认目标 ID。
