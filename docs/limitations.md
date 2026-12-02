# Limitations

Everything here is a known, tested boundary. Knowing it before you buy is worth more than finding out after.

## Not recorded

| Case | What happens | Workaround |
| --- | --- | --- |
| **iframes** | clicks inside an iframe are not captured | add `page.frameLocator('iframe').getByRole(...)` by hand |
| **shadow DOM** | elements inside an open shadow root are captured only when the click lands on a host element | locate the host, then use `locator('...').locator('...')` |
| **canvas / WebGL** | no elements to locate | coordinates or a screenshot comparison |
| **file inputs** | `setInputFiles` is not recorded | add `await page.setInputFiles(...)` by hand |
| **drag and drop** | recorded as separate mouse actions at best | write `page.dragAndDrop(...)` by hand |
| **hover menus** | a click that opens a menu is recorded, the hover itself is not | add `await locator.hover()` before the click |
| **multi-tab flows** | one tab per recording | record each tab separately, join with `waitForEvent('popup')` |
| **assertions** | not generated | add `expect()` where the flow should be proven |
| **values typed into `contenteditable`** | recorded as text, may include formatting | verify after export |

## Pages that cannot be recorded

- `chrome://` pages, `chrome-extension://` pages and the Chrome Web Store (Chrome blocks all extensions there).
- The built-in PDF viewer.
- Pages that refuse content scripts through a strict `Content-Security-Policy` — rare, but a page can block
  injected scripts. The recorder then records nothing; the badge will not appear.

## Browser support

- Chromium only (Chrome 116+, Edge, Brave, Arc, Opera, Vivaldi).
- No Firefox, no Safari: both lack the APIs (side panel, scripting world `MAIN`, session storage) the recorder
  relies on.

## Recording accuracy

- **Locator uniqueness** is checked against the live DOM with a matcher that approximates Playwright's. A page
  that changes between recording and running can still break a locator; that is what the fallback comments in
  the code are for.
- **Text locators are fragile.** `getByText('Save')` breaks when the copy changes. Where the app has no test id,
  add one and re-record.
- **`nth()` positions** are used when several elements share a locator. Those are the first thing to replace.
- **The JavaScript export is CommonJS** (`require('@playwright/test')`), which is what a default Playwright
  project uses. In an ESM project, change it to `import { test } from '@playwright/test';`.
- **Typing** is coalesced 450 ms after the last keystroke; the final value is what gets recorded. A field that
  reacts to every keystroke (search-as-you-type) records the final call, not the sequence.
- **Values are captured from the DOM**, so an input masked by the app (a card number shown as `•••• 4242`)
  may be recorded masked. Check `credit card`-style fields after export; the secret detector flags most of them.

## Secrets

- Automatic detection covers `type="password"`, `autocomplete` values for passwords, one-time codes and cards,
  and field names containing pass/secret/token/otp/card/cvc/ssn/iban.
- It cannot know that a plain field called `reference` holds something private. Review the exported `.env`
  section before sharing a test.
- Recorded step data lives in `chrome.storage.session` while the browser is open. **Clear** removes it.

## What the licence check does

Pro verification calls `https://api.gumroad.com/v2/licenses/verify` once when you paste a key, then keeps the
answer for 14 days offline. No page data, no usage data and no identifier of yours is sent with it.
