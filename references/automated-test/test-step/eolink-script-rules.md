# Eolink 脚本编写规范与内置函数

在编写 Eolink 自动化测试脚本（前置/后置脚本）时，必须严格遵守以下规范。

## 1. 核心编写规则
1. **内置函数优先**：必须使用 Eolink 提供的内置函数（如 `eo.info()`），严禁使用标准 JS 函数（如 `console.log()`）。
2. **JSON 字段必须是纯源码**：写入步骤 JSON 的 `script.before`、`script.after` 或 `case_code` 时，只保存 JavaScript 源码本身；禁止写入 ` ```javascript`、` ``` `、`&#x20;` 或其他 Markdown/HTML 包装。本文中的代码围栏仅用于 Markdown 文档展示，复制到 JSON 前必须移除。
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

## 3. 全部内置函数说明

以下函数目录为 Eolink 内置函数，当需要编写脚本时，根据业务需求选取合适的内置函数，禁止编造没有的内置函数，没有的内置函数通过 js 基础语法尝试解决，编写 Eolink 脚本时遵循本文件第 1 节规则。

### 变量操作

#### 全局变量

| 用途 | 函数 |
|---|---|
| 获取全部全局变量 | `eo.globals.all()` |
| 获取指定全局变量 | `eo.globals.get('param_key')` |
| 设置全局变量 | `eo.globals.set('param_key', 'param_value')` |
| 清除指定全局变量 | `eo.globals.unset('param_key')` |
| 清除全部全局变量 | `eo.globals.clear()` |

#### 环境变量

| 用途 | 函数 |
|---|---|
| 获取全部环境变量 | `eo.env.envParam` |
| 获取指定环境变量 | `eo.env.param.get('param_key')` |
| 设置环境变量 | `eo.env.param.set('param_key', 'param_value')` |
| 清除指定环境变量 | `eo.env.param.unset('param_key')` |
| 清除全部环境变量 | `eo.env.param.clear()` |

#### 用例临时变量

| 用途 | 函数 |
|---|---|
| 获取全部用例临时变量 | `eo.case.caseParam` |
| 获取指定用例临时变量 | `eo.case.param.get('param_key')` |
| 设置用例临时变量 | `eo.case.param.set('param_key', 'param_value')` |
| 清除指定用例临时变量 | `eo.case.param.unset('param_key')` |
| 清除全部用例临时变量 | `eo.case.param.clear()` |

#### 数据集临时变量

| 用途 | 函数 |
|---|---|
| 获取全部数据集临时变量 | `eo.dc.dcParam` |
| 获取指定数据集临时变量 | `eo.dc.param.get('param_key')` |
| 设置数据集临时变量 | `eo.dc.param.set('param_key', 'param_value')` |
| 清除指定数据集临时变量 | `eo.dc.param.unset('param_key')` |
| 清除全部数据集临时变量 | `eo.dc.param.clear()` |

#### 变量替换

- 替换变量为实际值：`eo.replaceVariables()`

### 请求信息

#### 请求地址

| 用途 | 函数 |
|---|---|
| 获取 URL | `eo.http.url.get()` |
| 获取替换变量后的 URL | `eo.http.url.parse()` |
| 获取环境中的请求地址前缀 | `eo.env.http.baseUrl.get()` |
| 设置 URL | `eo.http.url.set('new_url')` |

#### 请求头

| 用途 | 函数 |
|---|---|
| 获取所有请求头 | `eo.http.headerParam` |
| 获取指定请求头 | `eo.http.header.get('param_key')` |
| 新增或设置请求头 | `eo.http.header.set('param_key', 'param_value')` |
| 移除指定请求头 | `eo.http.header.unset('param_key')` |
| 清空所有请求头 | `eo.http.header.clear()` |
| 获取替换变量后的请求头 | `eo.http.header.parse()` |

#### Query 参数

| 用途 | 函数 |
|---|---|
| 获取所有 Query 参数 | `eo.http.queryParam` |
| 获取指定 Query 参数 | `eo.http.query.get('param_key')` |
| 新增或设置 Query 参数 | `eo.http.query.set('param_key', 'param_value')` |
| 移除指定 Query 参数 | `eo.http.query.unset('param_key')` |
| 清空所有 Query 参数 | `eo.http.query.clear()` |

#### Rest 参数

| 用途 | 函数 |
|---|---|
| 获取所有 Rest 参数 | `eo.http.restParam` |
| 获取指定 Rest 参数 | `eo.http.rest.get('param_key')` |
| 设置 Rest 参数 | `eo.http.rest.set('param_key', 'param_value')` |
| 移除指定 Rest 参数 | `eo.http.rest.unset('param_key')` |
| 清空所有 Rest 参数 | `eo.http.rest.clear()` |

#### 请求方法与请求体

- 获取请求方法：`eo.http.request.method`
- 获取或设置 JSON、XML 请求体：`eo.http.bodyParseParam`
- 获取或设置 Raw 请求体：`eo.http.bodyParam`
- 获取替换变量后的请求体：`eo.http.body.parse()`

### 响应信息

#### 返回头部

| 用途 | 函数 |
|---|---|
| 获取所有返回头 | `responseHeaders` 或 `eo.http.responseHeaderParam` |
| 获取指定返回头 | `responseHeaders['param_key']` 或 `eo.http.responseHeader.get('param_key')` |
| 设置返回头 | `eo.http.responseHeader.set('param_key', 'param_value')` |
| 删除指定返回头 | `eo.http.responseHeader.unset('param_key')` |
| 清空所有返回头 | `eo.http.responseHeader.clear()` |

#### 返回体

| 用途 | 函数 |
|---|---|
| 获取返回体 | `eo.http.response.get()` 或 `eo.http.responseParam` |
| 设置返回体 | `eo.http.response.set()` |

### 环境信息

#### HTTP 协议配置

| 用途 | 函数 |
|---|---|
| 获取协议 URL 前缀 | `eo.env.http.baseUrl.get()` |
| 设置协议 URL 前缀 | `eo.env.http.baseUrl.set('new_base_url')` |
| 获取协议头部参数 | `eo.env.http.header.get('param_key')` |
| 设置协议头部参数 | `eo.env.http.header.set('param_key', 'param_value')` |
| 删除协议头部参数 | `eo.env.http.header.unset('param_key')` |
| 清空协议头部参数 | `eo.env.http.header.clear()` |
| 获取所有协议 Query 变量 | `eo.env.http.queryParam` |
| 获取协议 Query 参数 | `eo.env.http.query.get('param_key')` |
| 设置协议 Query 参数 | `eo.env.http.query.set('param_key', 'param_value')` |
| 删除协议 Query 参数 | `eo.env.http.query.unset('param_key')` |
| 清空协议 Query 参数 | `eo.env.http.query.clear()` |
| 获取额外 Rest 参数 | `eo.env.http.rest.get('param_key')` |
| 设置额外 Rest 参数 | `eo.env.http.rest.set('param_key', 'param_value')` |
| 删除额外 Rest 参数 | `eo.env.http.rest.unset('param_key')` |
| 清空额外 Rest 参数 | `eo.env.http.rest.clear()` |

### 输入、输出与控制

| 用途 | 函数 |
|---|---|
| 输出信息 | `eo.info(data)` |
| 报断言失败并输出信息 | `eo.error(data)` |
| 中止脚本并输出信息 | `eo.stop(data)` |
| 中止并返回结果 | `eo.throw_err(response)` |
| 插入内置文件 | `eo.file(fileType)` |
| 插入图片文件 | `eo.img(fileType)` |
| 睡眠指定毫秒数 | `eo.sleep(milliseconds)` |
| 跳过当前执行 | `eo.skip()` |

### 加密与解密

| 用途 | 函数 |
|---|---|
| MD5 | `eo.md5(data)` |
| SHA1 | `eo.sha1(data)` |
| SHA256 | `eo.sha256(data)` |
| HmacSHA1 | `eo.HmacSHA1(data, key, {hash: 'base64'})` |
| HmacSHA256 | `eo.HmacSHA256(data, key, {hash: 'base64'})` |
| RSA-SHA1 | `eo.rsaSHA1(data, privateKey, [outputEncoding])` |
| RSA-SHA256 | `eo.rsaSHA256(data, privateKey, [outputEncoding])` |
| AES 加密 | `eo.aesEncrypt(data, password, [options])` |
| AES 解密 | `eo.aesDecrypt(data, password, [options])` |
| 国密 SM2 加密 | `sm2.doEncrypt(msgString, publicKey, cipherMode)` |
| 国密 SM3 | `sm3('abc')` |
| 国密 SM4 加密 | `sm4.encrypt(msg, key)` |

### 编码与解码

| 用途 | 函数 |
|---|---|
| JSON 编码 / 解码 | `eo.json.encode(obj)` / `eo.json.decode(str)` |
| XML 编码 / 解码 | `eo.xml.encode(obj)` / `eo.xml.decode(str)` |
| Base64 编码 / 解码 | `eo.base64.encode(str)` / `eo.base64.decode(str)` |
| URL 编码 / 解码 | `eo.urlEncode(data)` / `eo.urlDecode(data)` |
| JSONPath 提取 | `eo.jsonpath('jsonpath语句', data)` |
| XPath 提取 | `eo.xpath('xpath语句', data)` |

### 数据库操作

| 用途 | 函数 |
|---|---|
| MySQL 操作 | `eo.mysql({'dbID': '...', 'name': '...', 'SQL语句'})` |
| Oracle 操作 | `eo.oracle({'dbID': '...', 'name': '...', 'SQL语句'})` |

### 发起请求：`eo.execute`

使用 `eo.execute(request)` 发起请求。按请求要求设置 `bodyType`、`headers` 和 `body`。下面示例展示 form-data、JSON、XML、Raw 四种请求体类型：

#### Form-data 请求

```javascript
var formdata_api_demo = {
    "url": "https://api.eolink.com",
    "name": "FORM-DATA API Demo",
    "method": "POST",
    "headers": { "Content-Type": "application/x-www-form-urlencoded" },
    "bodyType": "form-data",
    "body": { "param_1": "value_1", "param_2": "value_2" },
    "timelimit": 1000
};
var formdata_result = eo.execute(formdata_api_demo);
if (formdata_result.response !== "") {
    eo.info(formdata_result.response);
}
```

#### JSON 请求

```javascript
var json_api_demo = {
    "url": "https://api.eolink.com",
    "name": "JSON API Demo",
    "method": "POST",
    "headers": { "Content-Type": "application/json" },
    "bodyType": "json",
    "body": { "param_1": "value_1", "param_2": "value_2" },
    "timelimit": 1000
};
var json_result = eo.execute(json_api_demo);
if (json_result.response !== "") {
    eo.info(json_result.response);
}
```

#### XML 请求

```javascript
var xml_api_demo = {
    "url": "https://api.eolink.com",
    "name": "XML API Demo",
    "method": "POST",
    "headers": { "Content-Type": "application/xml" },
    "bodyType": "xml",
    "body": { "root": { "book": [{ "name": "eolinker_book_1" }, { "name": "eolinker_book_2" }] } },
    "timelimit": 1000
};
var xml_result = eo.execute(xml_api_demo);
if (xml_result.response !== "") {
    eo.info(xml_result.response);
}
```

#### Raw 请求

```javascript
var raw_api_demo = {
    "url": "https://api.eolink.com",
    "name": "RAW API Demo",
    "method": "POST",
    "headers": { "Content-Type": "text/plain" },
    "bodyType": "raw",
    "body": "hello world",
    "timelimit": 1000
};
var raw_result = eo.execute(raw_api_demo);
if (raw_result.response !== "") {
    eo.info(raw_result.response);
}

## 4. 典型场景示例：变量提取与传递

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
