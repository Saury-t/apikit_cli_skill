# 自动化测试步骤命令

本页说明步骤的新增、查看和编辑。步骤 JSON 的结构与编辑差异见 [步骤 JSON 模板](templates.md)，字段取值见 [字段枚举与生成规则](templates-rules.md)，脚本写法见 [Eolink 脚本规范](eolink-script-rules.md)。

## 添加步骤

`apikit test case step add --case-id <caseId> --body <json字符串或文件> -m <type>`

- `--case-id <id>`：所属场景用例 ID，从 `apikit test case add` 获取。
- `--body <json字符串或文件>`：请求体，可传 JSON 字符串或 UTF-8 JSON 文件路径。
- `-m, --module <type>`：`0` 普通用例，`1` 模板用例；默认 `0`。

复杂 JSON 宜先写入文件，再将文件路径传给 `--body`，避免终端转义问题。

## 获取步骤详情

`apikit test case step get --conn-id <stepId> --case-id <caseId> --json`

- `--conn-id <id>`：步骤 ID。
- `--case-id <id>`：所属用例 ID。
- `-m, --module <type>`：`0` 普通用例，`1` 模板用例。
- `--json`：输出原始 JSON，供读取完整字段和格式化展示。

向用户展示结果时，读取 `--json` 返回的 `single_case_info`，按 [步骤详情 Markdown 格式](step-detail-format.md) 输出 API 接口文档。以接口名称与 `方法 URL` 为标题信息，分别整理请求头、路径参数、Query 参数、请求体、响应校验、脚本和执行设置；不要直接转述 CLI 的逐行字段或堆叠项目符号。只展示返回数据中实际存在的配置，枚举值转换为可读名称；不要把预期校验写成真实响应。

## 编辑步骤

`apikit test case edit --case-id <caseId> --conn-id <stepId> --body <json字符串或文件> -m <type>`

- `--case-id <id>`：所属场景用例 ID。
- `--conn-id <id>`：目标步骤 ID。可从报告 `survey` 的 `conn_id` 找到；已知 ID 时也可先用 `step get` 查看。
- `--body <json字符串或文件>`：修改后的步骤配置，格式与新增步骤共用 [步骤 JSON 模板](templates.md)；按模板中的“新增 vs 编辑”说明填写 `data.conn_id` 和 `data.case_id`。
- `-m, --module <type>`：`0` 普通用例，`1` 模板用例。

编辑会覆盖现有步骤配置。先用 `step get --json` 读取原配置，再将要保留的值填入编辑 JSON；不要把查询响应原样当作编辑 body。修改后再次获取步骤详情核对。

## 生成、检查和导入

开始生成前，确认项目根目录下有 `.apikit/automated-test/steps/`，没有则创建。多个步骤按“生成一个步骤 → 写入 JSON 文件 → 导入成功 → 处理下一个步骤”串行执行。将文件写到该目录，例如 `.apikit/automated-test/steps/step-01.json`，再执行 `apikit test case step add --case-id <caseId> --body .apikit/automated-test/steps/step-01.json`。

导入每个步骤前，按 [步骤 JSON 模板](templates.md) 生成，并逐项检查：

1. 若有变量提取，`script.after` 中的函数必须符合 [Eolink 脚本规范](eolink-script-rules.md)。不得使用 `pm.response.json()`、`console.log()`、`axios`、`fetch()` 等非 Eolink 调用；可使用规范中定义的 `eo.json.decode()`、`eo.http.response.get()`、`eo.jsonpath()`、`eo.env.param.set()`、`eo.info()`、`eo.error()` 等。Body 或 Header 的变量提取必须在 `script.after` 中编写提取及设置环境变量的脚本，不能只填写 `resultParam`。
2. 按 Swagger 中的请求体类型映射 Content-Type 与字段；见 [字段枚举与生成规则](templates-rules.md) 的 B 节。
3. REST 路径参数同时写入 URL 路径和 `restful_param`；Query 参数同时写入 URL 末尾和 `url_param`。
4. URL、Body、Header 中使用的 `{{变量名}}`，需已由前置步骤脚本设置。
5. 字段枚举值符合 [字段枚举与生成规则](templates-rules.md)；`param_match` 不为空，`message_encoding` 为 `utf-8`，并检查模板列出的其他必填字段。

任一项检查失败时，重新生成该步骤的 JSON，检查通过后再导入。
