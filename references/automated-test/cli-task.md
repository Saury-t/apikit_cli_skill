# 自动化测试任务命令

## `apikit test task list`

`apikit test task list --json` 获取任务列表。可按需组合：

| 选项 | 用途 |
|---|---|
| `-k, --keyword <keyword>` | 搜索关键词 |
| `-b, --branch <id>` | 分支 ID |
| `-g, --group <id>` | 分组 ID |
| `-r, --test-result <result>` | 结果状态，如 `[0,1,2]` |
| `--json` | 输出原始 JSON |

结果状态：`0` 未测试、`1` 通过、`2` 未通过、`3` 测试中、`4` 异常、`5` 终止。

## `apikit test task run`

`apikit test task run <taskId> --json` 触发指定任务。可用 `-e, --env <id>` 覆盖环境，`-b, --branch <id>` 覆盖分支，`--tags <tags>` 覆盖用例标签，`--data-tags <tags>` 覆盖数据集标签。`--json` 输出 JSON 结果。无覆盖需求时只传任务 ID。
