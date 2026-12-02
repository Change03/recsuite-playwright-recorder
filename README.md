# RecSuite

**Record a flow in your own browser. Get a Playwright suite you can commit.**

RecSuite is a Chrome extension (Manifest V3, no build step, no account, nothing uploaded) that watches what you
do on a page and writes the Playwright test for it — not a snippet of raw `codegen` output, but a working
project: config, page objects, fixtures, `.env` handling, a CI workflow and a spec that reads like a person
wrote it.

```
record → review → export → npm install && npm test
```

![The RecSuite recorder panel: eight recorded steps, each with the locator that will be written, and Download project](assets/panel.png)

| | |
| --- | --- |
| **Get RecSuite** | <https://hwmich5.gumroad.com/l/recsuite> |
| **Privacy policy** | [PRIVACY.md](PRIVACY.md) |
| **Docs** | [install](docs/install.md) · [usage](docs/usage.md) · [generated project](docs/generated-project.md) · [limitations](docs/limitations.md) · [troubleshooting](docs/troubleshooting.md) |

> **What this repository is.** Documentation and screenshots for RecSuite. The extension is commercial
> software sold on Gumroad — its source code is not published here, is not open source, and nothing in this
> repository is a build of it. The licence terms are in [LICENSE](LICENSE).

## Why this exists

Playwright's built-in `codegen` is a good recorder. What it produces is a draft: one file, a hard-coded URL,
literal passwords, one `test()` with no structure, and locators you are expected to clean up by hand.

RecSuite keeps the recording and improves the output:

| | Playwright `codegen` | RecSuite |
| --- | --- | --- |
| Where you record | a fresh browser profile | your own browser, your own logged-in session |
| Output | one spec file | spec + page objects + fixtures + config + CI |
| Passwords | written into the file | `process.env.PASSWORD` and a `.env.example` |
| URLs | absolute, per file | `baseURL` from `BASE_URL`, paths only |
| Structure | flat list of calls | `test.step()` per screen, intent methods (`fillEmailInput`) |
| Locators | best guess | test id → role+name → label → placeholder → alt → title → text → id → CSS, each checked for uniqueness on the page |
| Clicking through | one line each | cleaned up: typing coalesced, double clicks merged, duplicate navigations dropped |

![Raw codegen output next to a RecSuite export of the same checkout flow](assets/codegen-vs-recsuite.png)

## What the export looks like

The recording is grouped by the screen each step happened on, each screen becomes a page object, and each
action becomes a method named after the element it touches:

```ts
import { test } from './fixtures';

test.describe('cart to order', () => {
  test('cart to order', async ({ cartPage, checkoutPage, orderId42Page }) => {
    await test.step('Cart', async () => {
      await cartPage.goto();
      await cartPage.clickCheckoutButton();
    });
    await test.step('Checkout', async () => {
      await checkoutPage.goto();
      await checkoutPage.fillEmailInput('buyer@example.com');
      await checkoutPage.fillPasswordInput(process.env.PASSWORD ?? '');
      await checkoutPage.checkIAgreeToTheTermsCheckbox();
      await checkoutPage.selectCountrySelect('KR');
      await checkoutPage.clickPayNowElement();
    });
    await test.step('Order 42', async () => {
      await orderId42Page.goto();
      await orderId42Page.pressTrackOrderButton('Enter');
    });
  });
});
```

![The generated project: every file, and what each one is for](assets/export-files.png)

```
cart-to-order/
README.md                       how to run what you just downloaded
package.json                    @playwright/test only
playwright.config.ts            baseURL, trace on failure, .env loader (no dotenv)
tsconfig.json                   strict
.env.example                    BASE_URL + one variable per recorded secret
.gitignore
pages/base.page.ts              shared goto()
pages/cart.page.ts              locators + intent methods for that screen
pages/checkout.page.ts
tests/fixtures.ts               page objects injected into every test
tests/cart.spec.ts              the recorded flow, grouped with test.step()
.github/workflows/playwright.yml  CI run, HTML report as an artifact
```

A page object from [docs/generated-project.md](docs/generated-project.md):

```ts
export class CheckoutPage extends BasePage {
  protected readonly path = '/checkout';

  readonly emailInput: Locator;
  readonly payNowButton: Locator;

  constructor(page: Page) {
    super(page);
    this.emailInput = page.getByLabel('Email');
    this.payNowButton = page.getByTestId('pay-now');
  }

  async fillEmailInput(value: string): Promise<void> {
    await this.emailInput.fill(value);
  }

  async clickPayNowButton(): Promise<void> {
    await this.payNowButton.click();
  }
}
```

## How a locator gets chosen

Every element is turned into an ordered list of candidates, best first, and the first one that matches
**exactly one element** on the live page is the one written:

1. the test id attribute (`data-testid` by default, configurable)
2. ARIA role + accessible name — `getByRole('button', { name: 'Checkout' })`
3. a form control's label — `getByLabel('Email')`
4. placeholder, alt text, title
5. the element's own visible text
6. a hand-written-looking `id` (generated ones such as `:r1:`, `mui-1234`, `radix-…` are skipped)
7. a structural CSS path, only as a last resort

Uniqueness is checked against the page before the step is accepted, and `.nth()` appears only when several
elements genuinely share a locator — the first thing to replace before you commit.

## Secrets

A field detected as a credential is recorded as an environment variable name, never as text:

- `type="password"`
- `autocomplete` values for passwords, one-time codes and cards
- names, ids or labels containing `pass`, `secret`, `token`, `otp`, `card`, `cvc`, `ssn`, `iban`

A password field's value is never read out of the page, so it cannot end up in the export or in `chrome.storage`.
`.env.example` gets `PASSWORD=your-password`, and the generated config loads `.env` itself — no `dotenv`
package, and variables already set in your shell or CI win over the file.

## Noise removed before you see it

The recorder takes raw events; the export only contains steps worth keeping. Typing is coalesced into one
`fill` 450 ms after the last keystroke, a double click becomes one `dblclick`, a navigation that fires twice is
recorded once, fills you abandoned are dropped, a repeated check/uncheck of the same box disappears, and
clicking the same element twice by accident does not become two clicks.

## What it records — and what it does not

Records: clicks and double clicks, typing (coalesced), selects, checkboxes and radios, `Enter`, `Escape`,
`Tab` and arrow keys, full page loads, SPA navigation (`pushState`, `replaceState`, `popstate`, `hashchange`),
and the page each step happened on.

Does not record: iframes, shadow-DOM internals, canvas, file uploads, drag and drop, hover-only menus, or
multi-tab flows — and it does not generate assertions. A recording proves a flow can be walked, not that it is
correct. The full, deliberately short list is in [docs/limitations.md](docs/limitations.md).

## Requirements

- Chrome 116+ (or Edge, Brave, Arc, Opera — Chromium only, no Firefox or Safari)
- Any http/https page, including localhost and staging
- Node 18+ and Playwright 1.40+ to run an exported project

## Free and Pro

Recording, step review, code preview and single-file export (TypeScript, JavaScript, Python) are free. The full
project export — page objects, fixtures, config, CI — is the Pro version, a one-time purchase on
[Gumroad](https://hwmich5.gumroad.com/l/recsuite); the licence key unlocks it on that browser, with 14 days
between checks so it keeps working offline. The current price is on the product page.

## Privacy

No server, no analytics, no account. Recordings live in `chrome.storage.session` and are gone when the browser
closes or you press **Clear**. The only network call is the licence check to Gumroad, and only when you press
**Verify**. Details, including why each permission exists:
[PRIVACY.md](PRIVACY.md) — this is the policy URL used for the Chrome Web Store listing.

## This repository

```
README.md       what RecSuite is, and what the export looks like
PRIVACY.md      privacy policy for the extension (and the Web Store listing)
LICENSE         the commercial licence RecSuite is sold under
docs/           install, usage, generated project, limitations, troubleshooting
assets/         screenshots rendered from the product's own palette and real generator output
```

There is no extension source or release archive here — buy the product on
[Gumroad](https://hwmich5.gumroad.com/l/recsuite) to get the unpacked extension, the demo shop, the test suite
behind these numbers and the docs.

## Licence

Commercial, one developer, unlimited personal and client projects; a team of up to ten developers needs the
Team version. The extension itself may not be resold or redistributed. The test code it generates is yours,
with no restrictions and no attribution required. Full terms: [LICENSE](LICENSE).
