# FormBoundary 支持与限制 / Support and Limitations

## 联系方式 / Contact

- 邮箱 / Email: **wkm534470831@gmail.com**
- 微信 / WeChat: **kmin_w**

获取 Pro 激活码、续期、换机重签或反馈兼容问题，请通过以上方式联系。FormBoundary 采用人工处理 Pro 激活，扩展内没有支付页面。

Use these channels for compatibility reports, Pro activation-code requests, renewal, or device re-signing. Pro activation is handled manually; the extension contains no payment page.

## 反馈问题时请提供 / What to include

- FormBoundary 和 Chrome 版本；
- 页面类型、字段类型、预期结果、实际结果和复现步骤；
- 尽可能提供可公开访问的最小复现页面；
- 激活问题可私下提供 Activation ID；
- 不要公开密码、Token、私钥、完整激活码或机密生产数据。

Please include the FormBoundary and Chrome versions, page and field types, expected and actual results, and reproduction steps. When possible, provide a public minimal reproduction page. Never post passwords, tokens, private keys, full activation codes, or confidential production data.

## 当前支持范围 / Supported scope

FormBoundary 当前支持可见的原生 `input`、`textarea` 和 `select` 字段，以及仍使用原生输入框的已验证 React 场景。它比较公开 HTML 约束与触发 `input`、`change`、`blur` 后浏览器暴露的客户端 validity。

FormBoundary supports visible native `input`, `textarea`, and `select` fields, plus verified React scenarios that still use native inputs. It compares public HTML constraints with the client-side browser validity exposed after `input`, `change`, and `blur` events.

## 已知限制 / Known limitations

- 不自动提交表单；
- 不测试仅在 Submit 时执行的校验；
- 不测试服务端、API 或隐藏业务规则；
- 不保证兼容自定义组件、Shadow DOM、iframe 或多步骤流程；
- 如果网页只显示自定义错误文字而不更新字段 validity，扩展无法可靠判断；
- 不提供 SQL 注入、XSS、验证码绕过等攻击性 payload。

FormBoundary does not automatically submit forms, test validation that runs only on Submit, or test server-side/API/hidden business rules. Compatibility with custom components, Shadow DOM, iframes, and multi-step flows is not guaranteed. Visual error messages cannot be judged reliably unless the page also updates browser field validity. The extension does not provide offensive payload libraries.

## 删除本地数据 / Delete local data

用户可以在扩展中删除报告或移除本地许可证。卸载 FormBoundary 会清除扩展控制的本地存储。已导出的 JSON/CSV 文件需要由用户自行从电脑中删除。

Users can delete reports or remove the local license in the extension. Removing FormBoundary from Chrome clears extension-controlled local storage. Exported JSON/CSV files must be deleted by the user from their computer.
