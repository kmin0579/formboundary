# FormBoundary 隐私政策 / Privacy Policy

生效日期 / Effective date: 2026-08-05

## 中文

### 1. 产品用途

FormBoundary 是一款本地运行的 Chrome 扩展，用于检查网页中可见原生表单字段声明的 HTML 验证约束，与用户主动运行测试值后字段的客户端校验状态是否一致。

### 2. 扩展处理的信息

仅在用户主动点击“扫描表单”或运行测试 Case 后，FormBoundary 才会读取当前标签页中可见表单字段的标签、名称、类型、公开验证约束、可选项、测试请求值、实际值、浏览器 validity 状态和验证消息。页面标题和 URL 仅用于识别保存在本机的测试方案和报告。

### 3. 本地处理与存储

扫描、Case 生成、执行、结果比较、许可证验证和报告生成均在用户浏览器本地完成。用户设置、Activation ID、激活码、保存的测试方案和报告可能保存在当前 Chrome 配置的 `chrome.storage.local` 中。

### 4. 不上传、不出售、不用于广告

当前版本没有开发者运营的服务器 API、账号系统、分析 SDK、广告 SDK、云同步或远程代码。扩展不会把网页内容、表单字段、输入值、URL、报告、Activation ID 或激活码传输给开发者或第三方，也不会出售用户数据或将其用于广告、信用评估等用途。

### 5. 敏感字段与表单提交

扩展默认跳过密码字段，以及名称疑似包含银行卡、CVV、SSN、身份证、护照等敏感信息的字段。FormBoundary 不会自动点击提交按钮、调用表单提交接口或上传测试结果。

### 6. 数据保留与删除

本地信息会保留在 Chrome 配置中，直至用户删除相应报告或本地许可证、清除扩展数据，或者卸载扩展。导出的 JSON 和 CSV 文件由用户自行管理，开发者无法访问。

### 7. 用户主动联系

如果用户主动通过邮箱或微信联系开发者，通信内容由相应通信服务提供商处理，不是扩展自动收集。请勿发送密码、私钥、完整激活码或机密生产表单数据。

### 8. 政策更新与联系方式

如果扩展的数据处理方式发生变化，本政策将同步更新。

- 邮箱：wkm534470831@gmail.com
- 微信：`kmin_w`

---

## English

### 1. Purpose

FormBoundary is a locally running Chrome extension that checks whether validation constraints declared by visible native HTML form fields match the fields' client-side validity after user-initiated test inputs.

### 2. Information handled by the extension

Only after the user explicitly scans a form or runs a test case, FormBoundary may read visible form-field labels, names, types, declared validation constraints, selectable options, requested test values, resulting values, browser validity states, and validation messages in the active tab. The page title and URL are used only to identify locally saved plans and reports.

### 3. Local processing and storage

Scanning, case generation, execution, comparison, license verification, and report generation occur locally in the browser. Settings, an Activation ID, an activation code, saved test plans, and reports may be stored in `chrome.storage.local` in the user's current Chrome profile.

### 4. No transmission, sale, or advertising

The current version has no developer-operated server API, account system, analytics SDK, advertising SDK, cloud sync, or remote code. It does not transmit pages, form fields, entered values, URLs, reports, Activation IDs, or activation codes to the developer or third parties. It does not sell user data or use it for advertising or credit-related purposes.

### 5. Sensitive fields and form submission

Password fields and fields whose names appear to contain card, CVV, SSN, national-ID, passport, or similar sensitive terms are skipped by default. FormBoundary does not automatically click Submit, call form-submission APIs, or upload test results.

### 6. Retention and deletion

Locally saved information remains in the Chrome profile until the user deletes the relevant report or local license, clears extension data, or removes the extension. Exported JSON and CSV files are controlled by the user and are not accessible to the developer.

### 7. User-initiated communication

If a user contacts the developer by email or WeChat, that communication is handled by the selected communication provider and is not automatically collected by the extension. Users should not send passwords, private keys, full activation codes, or confidential production-form data.

### 8. Changes and contact

This policy will be updated if the extension's data practices change.

- Email: wkm534470831@gmail.com
- WeChat: `kmin_w`
