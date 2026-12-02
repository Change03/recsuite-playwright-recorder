# Privacy

RecSuite has no server. It has no analytics, no telemetry, no advertising and no account.

## What stays in your browser

- **Recorded steps** — element descriptions, the locators chosen, the text you typed (except passwords) and the
  pages you visited during a recording. Stored in `chrome.storage.session`, which Chrome clears when the browser
  closes. Pressing **Clear** in the panel deletes them immediately.
- **Settings** — base URL, test name, test id attribute, language. `chrome.storage.local`.
- **Licence record** — the key you pasted, the email Gumroad returned and the time of the last check.
  `chrome.storage.local`.

Exports are created on your machine and downloaded with the browser's normal download mechanism.

## What leaves your browser

Only one request, and only when you press **Verify** in the licence dialog:

```
POST https://api.gumroad.com/v2/licenses/verify
product_id=<the RecSuite product id>&license_key=<your key>&increment_uses_count=false
```

Gumroad answers whether the key is valid and not refunded. No page content, no URL, no step data and no
identifier of yours is included. The answer is cached for 14 days so the extension keeps working offline.

## Permissions and why each one exists

| Permission | Why |
| --- | --- |
| `activeTab`, `scripting` | attach the recorder to the tab you press Start on |
| `http://*/*`, `https://*/*` | keep recording across page navigations in that tab |
| `storage` | keep the current recording and your settings |
| `sidePanel` | the recorder panel |
| `tabs` | know which tab is being recorded |
| `downloads` | save the exported spec and project ZIP |

The extension does not read cookies, does not touch `localStorage` of the pages you visit, and does not run on
pages where you have not started a recording. The recorder is registered only while a recording is running and
is unregistered when you press Stop or Finish.

## Passwords

A field detected as a credential (`type="password"`, `autocomplete` for passwords/one-time codes/cards, or a name
containing pass/secret/token/otp/card/cvc/ssn/iban) is recorded as an environment variable name. Its value is
never read out of the page and never stored.

## Contact

Issues and questions: reply to your Gumroad receipt.
