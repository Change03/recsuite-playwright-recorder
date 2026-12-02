# The generated project

Every file is plain text. Nothing is generated at test time, so you can edit any of it and the suite keeps
working.

```
README.md
package.json
playwright.config.ts
tsconfig.json
.env.example
.gitignore
pages/base.page.ts
pages/<screen>.page.ts
tests/fixtures.ts
tests/<flow>.spec.ts
.github/workflows/playwright.yml
```

## playwright.config.ts

- `baseURL: process.env.BASE_URL ?? '<the URL you recorded on>'` — change `.env` to point at staging.
- `trace: 'retain-on-failure'`, `screenshot: 'only-on-failure'` — a failed run leaves evidence.
- Loads `.env` with eight lines of `fs.readFileSync`, so you do not need `dotenv`.
- One Chromium project. Add Firefox or WebKit by copying the project entry.

## pages/

One class per screen you touched.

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

- Locators are `readonly` properties, so Playwright's auto-waiting and retries apply.
- Methods take the value as a parameter: tests own the data, page objects own the interaction.
- Repeated actions on the same element produce one method, not five.
- Names come from the element: `getByLabel('Email')` becomes `emailInput`, `getByTestId('pay-now')` becomes
  `payNowButton` when the role is known, `payNowElement` when it is not.

## tests/fixtures.ts

Page objects are fixtures, so a test asks for the screens it needs and gets fresh instances:

```ts
test('cart to order', async ({ cartPage, checkoutPage }) => { ... });
```

Add your own fixtures here (an API client, a seeded user) — this is the file to grow.

## tests/&lt;flow&gt;.spec.ts

```ts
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
      ...
    });
  });
});
```

`test.step()` blocks follow the screens you visited, so a failure report names the step that broke instead of
"line 34".

## .env.example

```ini
BASE_URL=http://localhost:3000

# Recorded secrets — never commit real values.
PASSWORD=your-password
```

Copy to `.env`, fill in real values, keep `.env` out of git (`.gitignore` already does).

## CI

`.github/workflows/playwright.yml` runs on pushes and pull requests, installs Chromium, runs the tests with
`BASE_URL` from repository secrets, and uploads the HTML report as an artifact for seven days.

Add every secret the suite needs to **Settings → Secrets and variables → Actions**.

## What the generator deliberately leaves out

- **Assertions.** A recording proves the flow can be walked, not that it is correct. Add `expect(...)` at the
  points that matter.
- **Test data setup.** Data created through the UI is slow and order-dependent; move it to an API call or a
  fixture once the flow is stable.
- **Network mocking.** Use `page.route()` by hand where a test needs a deterministic response.
