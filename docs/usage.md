# Usage

## Before you record

- Have the flow you want to test open in a tab **in the same window** you will record in.
- Know the base URL of your app (`http://localhost:3000`, `https://staging.example.com`). The export uses
  paths and puts the origin in `BASE_URL`, so you can point the same test at staging or production.
- If your flow needs a login, decide now: record the login as its own flow, or start signed in (see
  [Authentication](#authentication)).

## Recording

1. Click the RecSuite icon in the toolbar.
2. Press **Start recording**. The popup closes and a badge appears in the bottom-right corner of the page:

   `● RecSuite  3   Undo  Pause  Finish`

3. Use the app normally:

   | You do | RecSuite records |
   | --- | --- |
   | click a button | `click` with the best locator for that element |
   | type into a field | one `fill` with the final value, 450 ms after you stop typing |
   | pick a select option | `select` with the option value |
   | tick a checkbox | `check` / `uncheck` |
   | press Enter | `press('Enter')` |
   | navigate (link, form submit, SPA route change) | `goto` for the new page |

4. Mistakes are cheap:
   - **Undo** on the badge removes the last step.
   - **Pause** stops recording while you set up data.
   - In the panel, the **×** next to a step deletes it.

5. Press **Finish**. The panel opens with every step listed.

## The panel

- **Steps** — the raw list. Each row shows the action, the element name and the locator that will be written.
- **Export settings** — test name, base URL, test id attribute (`data-testid` by default), language.
- **Preview code** — the exact file you are about to download. Free tier.
- **Download spec** — one `.spec.ts`, `.spec.js` or `.spec.py`. Free tier.
- **Download project** — the full project as a ZIP. Pro.

Give the test a name that says what it proves: `checkout with saved card`, not `test 1`. The name becomes the
`test()` title, the file name and the ZIP name.

## Exporting to TypeScript, JavaScript or Python

- **TypeScript** is the main target: a project with page objects.
- **JavaScript** is a single CommonJS spec, same steps, no types.
- **Python** is a `pytest-playwright` test: `page.get_by_role(...)`, `os.environ` for secrets.

The Python and JavaScript exports are single files on purpose: they are meant to drop into an existing suite,
not to replace one.

## Authentication

Recording a login puts a real sign-in into every test, which is slow and puts the password in `.env`.

The better pattern, which the generated project supports as-is:

1. Record only the login flow and export it.
2. Turn the generated spec into a setup project that saves the session:

```ts
// tests/auth.setup.ts
import { test as setup, expect } from '@playwright/test';

const authFile = 'playwright/.auth/user.json';

setup('sign in', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('Email').fill(process.env.EMAIL ?? '');
  await page.getByLabel('Password').fill(process.env.PASSWORD ?? '');
  await page.getByRole('button', { name: 'Sign in' }).click();
  await expect(page.getByRole('heading', { name: 'Dashboard' })).toBeVisible();
  await page.context().storageState({ path: authFile });
});
```

3. In `playwright.config.ts`, add the setup project and the storage state to the Chromium project:

```ts
projects: [
  { name: 'setup', testMatch: /.*\.setup\.ts/ },
  {
    name: 'chromium',
    use: { ...devices['Desktop Chrome'], storageState: 'playwright/.auth/user.json' },
    dependencies: ['setup'],
  },
],
```

4. Record every other flow while signed in, and export it. Those tests start authenticated.

Keep `playwright/.auth/` in `.gitignore`: it is a session token.

## Recording a flow that spans several tabs or windows

The recorder follows one tab. If a click opens a new tab (payment provider, OAuth), stop recording, finish that
tab's flow, and record the rest separately. Add `page.waitForEvent('popup')` by hand where the flow needs it.

## Re-recording after a UI change

Record the flow again and let the extension write a fresh file, then diff it against the old one. The locators
are deterministic, so the diff shows what actually changed on the page — usually the useful part of the review.
