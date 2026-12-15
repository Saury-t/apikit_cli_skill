# Apikit CLI 场景用例管理指令

用于在自动化测试项目中创建场景用例。需要保存的流程用例规划资料放在 `.apikit/automated-test/cases/`；步骤 JSON 放在 `.apikit/automated-test/steps/`。编辑已有用例中的步骤见 [步骤命令](test-step/cli-step.md)。

- **添加场景用例基本信息**：
  `apikit test case add -n <name> -g <groupId> -b <branchId> -m <type> -p <priority>`
  - **[注意]**：该指令**不支持** `-d` (description) 短选项。
  - *参数说明*：
    - `-n, --name <name>`: 用例名称。
    - `-g, --group <id>`: 分组 ID。
    - `-b, --branch <id>`: 分支 ID。
    - `-m, --module <type>`: 模块类型 (0: 普通用例, 1: 模板用例)。默认为 "0"。
    - `-p, --priority <level>`: 优先级 (0-9)。默认为 "0"。
    - `--tags <tags>`: 用例标签 (逗号分隔)。
  - *用途*：在指定的分支和分组下创建自动化测试用例的基本信息，获取用例 ID 后可使用 `apikit test case step add` 导入步骤。

创建时默认使用 `-m 0` 创建普通测试用例；只有用户主动要求模板用例时才使用 `-m 1`。保存创建结果中的用例 ID 与名称，后续导入步骤时使用该 ID。
