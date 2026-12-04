# `apikit test case exec`：即时执行场景用例

该命令按用例 ID 或其他筛选条件发起自动化测试；返回报告 ID 时记录该 ID，供报告命令查询。示例：

```text
apikit test case exec -e <envId> -b <branchId> --case-id <id1,id2> -w 1 --json
```

| 选项 | 用途 |
|---|---|
| `-e, --env <id>` | 执行环境 ID |
| `-b, --branch <id>` | 分支 ID |
| `--case-id <ids>` | 用例 ID，多个用逗号分隔 |
| `-g, --group <id>` | 分组 ID |
| `--tags <tags>` | 标签，多个用逗号分隔 |
| `--email <emails>` | 报告接收邮箱，多个用逗号分隔 |
| `-w, --way <way>` | `1` 串行、`0` 并行；默认 `1` |
| `-p, --priority <priority>` | 按优先级筛选 |
| `--plan <id>` | 测试计划 ID |
| `--cookie <status>` | Cookie 继承状态，`0` 不继承、`1` 继承；默认 `0` |
| `--retry <status>` | 是否重试，`0` 否、`1` 是；默认 `0` |
| `--retry-count <count>` | 重试次数 |
| `--retry-interval <interval>` | 重试间隔，单位秒 |
| `--json` | 输出 JSON 结果 |

源 skill 约定指定本次场景用例时显式传 `-e`、`-b`、`--case-id`；CLI 帮助也允许使用 `--group` 等条件筛选，不能把这一约定误写成 CLI 参数的强制必填。未使用的筛选条件无需传入。
