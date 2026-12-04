# Eolink 脚本编写规范与内置函数

在编写 Eolink 自动化测试脚本（前置/后置脚本）时，必须严格遵守以下规范。

## 1. 核心编写规则
1. **内置函数优先**：必须使用 Eolink 提供的内置函数（如 `eo.info()`），严禁使用标准 JS 函数（如 `console.log()`）。
2. **代码块封装**：所有脚本代码必须包裹在 JavaScript Markdown 代码块中。
3. **语言要求**：所有注释和输出信息必须使用简体中文。
4. **错误处理**：提取变量失败时，必须使用 `eo.error()` 抛出明确的错误信息。

---

## 2. 常用内置函数

### A. 变量操作 (环境变量)
- **获取环境变量**: `eo.env.param.get('key')`
- **设置环境变量**: `eo.env.param.set('key', 'value')`
- **清除环境变量**: `eo.env.param.unset('key')`

### B. 响应信息获取 (后置脚本常用)
- **获取所有返回体**: `eo.http.response.get()` 或 `eo.http.responseParam`
- **JSONPath 提取**: `eo.jsonpath('$.path.to.data', responseData)`
- **获取返回头部**: `eo.http.responseHeader.get('key')`

### C. 输入输出与断言
- **打印日志**: `eo.info(data)`
- **断言失败**: `eo.error(data)`
- **中止执行**: `eo.stop(data)`

### D. 编码与解码
- **JSON 解码**: `eo.json.decode(str)`
- **Base64 编码**: `eo.base64.encode(str)`

---

## 3. 典型场景示例：变量提取与传递

### 场景：从登录接口提取 Token 并存入环境变量
```javascript
// 1. 获取返回体并解码
var responseData = eo.json.decode(eo.http.response.get());

// 2. 使用 JsonPath 提取目标字段
var token = eo.jsonpath('$.data.token', responseData);

// 3. 校验并设置环境变量
if (token) {
    eo.env.param.set('token', token);
    eo.info('成功提取 Token: ' + token);
} else {
    eo.error('Token 提取失败，请检查返回结构');
}
```

### 场景：引用变量
在后续步骤的 URL、Header 或 Body 中，直接使用 `{{token}}` 即可引用。