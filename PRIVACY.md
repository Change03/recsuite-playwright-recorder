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

The table describes version 1.0.1. Version 1.0.0 also requested `activeTab` and `tabs`.

| Permission | Why |
| --- | --- |
| `scripting` | attach the recorder when you start a recording |
| `http://*/*`, `https://*/*` | follow page navigations in the selected tab, including between sites, and contact Gumroad when you verify a licence |
| `storage` | keep the current recording and your settings |
| `sidePanel` | the recorder panel |
| `downloads` | save the exported spec and project ZIP |

RecSuite leaves site cookies and `localStorage` untouched. During a recording, Chrome registers scripts for
HTTP and HTTPS pages. Only the selected tab contributes steps to the recording. Pressing Stop or Finish
unregisters the scripts for future page loads.

## Passwords

A field detected as a credential (`type="password"`, `autocomplete` for passwords/one-time codes/cards, or a name
containing pass/secret/token/otp/card/cvc/ssn/iban) is represented by an environment variable name in the
export. Version 1.0.1 skips reading the input value when buffering an edit to a detected credential field.

## Contact

Issues and questions: reply to your Gumroad receipt.
