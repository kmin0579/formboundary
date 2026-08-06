# FormBoundary Support and Limitations

## Contact

- Email: **wkm534470831@gmail.com**
- WeChat: **kmin_w**

Use these channels for compatibility reports, Pro activation-code requests, renewals, or device re-signing. Pro activation is handled manually; the extension contains no payment page.

## What to include in a support request

Please provide:

- The installed FormBoundary version;
- The Chrome version;
- The page type and affected field type;
- The expected result and actual result;
- Clear reproduction steps;
- A publicly accessible minimal reproduction page, when possible.

For activation assistance, you may provide the Activation ID privately. Never post or send passwords, authentication tokens, private keys, full activation codes, or confidential production data.

## Supported scope

FormBoundary supports visible native `input`, `textarea`, and `select` fields, plus verified React scenarios that still use native inputs. It compares publicly declared HTML constraints with the client-side browser validity exposed after `input`, `change`, and `blur` events.

## Known limitations

FormBoundary:

- Does not automatically submit forms;
- Does not test validation that runs only in a Submit handler;
- Does not test server-side, API, or hidden business rules;
- Does not guarantee compatibility with custom components, Shadow DOM, iframes, or multi-step flows;
- Cannot reliably judge a visual error message unless the page also updates browser field validity;
- Does not provide SQL injection, XSS, CAPTCHA-bypass, or other offensive payload libraries;
- Does not guarantee compatibility with every website.

## Deleting local data

Users can delete reports or remove the local license in the extension. Removing FormBoundary from Chrome clears extension-controlled local storage. Exported JSON and CSV files must be deleted separately by the user from their computer.
