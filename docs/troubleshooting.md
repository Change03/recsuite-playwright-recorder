# Troubleshooting

## The badge does not appear

- The page must be `http://` or `https://`. Chrome pages, the Web Store and the PDF viewer cannot be scripted.
- Reload the tab after pressing **Start recording** if the page was already open before the extension was
  installed.
- Check that the tab is in the same window you started recording from; the recorder follows one tab.

## Steps are empty after clicking around

- Was the recording paused? The badge shows **Resume** while paused.
- If the page uses a framework that replaces the document (`document.write`, some legacy islands), the content
  script can be dropped. Reload and continue; the recording survives.
- If the page has a strict CSP that blocks injected scripts, the recorder cannot attach. This is documented in
  [limitations.md](limitations.md).

## A click was recorded on the wrong element

That happens with transparent overlays and icon fonts. In the panel, delete the step and click the actual
element with DevTools open to see what is on top, or add a `data-testid` to the element and re-record.

## "Download project" asks for a licence

That is the Pro export. Paste the licence key from your Gumroad receipt in the panel footer. If the key is
valid and the panel still says *Free*, the request could not reach Gumroad — check your connection, or use the
free single-file export meanwhile.

## The licence stopped working after a while

Verification is cached for 14 days offline. Open the panel → **Enter licence key** → **Verify** to renew it.

## The generated test fails immediately

1. `npm install` then `npx playwright install chromium`.
2. Check `.env` exists and `BASE_URL` points at a running app.
3. Run headed: `npx playwright test --headed` — you see where it stops.
4. Open the trace: `npx playwright show-report`, click the failure, open the trace viewer.

Most first failures are one of: the app was not running, the flow needed data that did not exist, or a
`getByText` locator that moved. Fix the locator first.

## The generated test passes locally but fails in CI

- `BASE_URL` must be a secret in the repository, and the app must be reachable from the runner.
- Tests that record a login need `.env` values in CI as well.
- If the suite runs in parallel against shared data, serialise the flow: `test.describe.configure({ mode: 'serial' })`.

## Python export

The generated file imports `os` only when a secret was recorded. Run it with:

```bash
pip install pytest playwright pytest-playwright
playwright install chromium
pytest test_checkout.py
```

## Where is my recording stored?

In `chrome.storage.session` for the current browser session. Closing the browser, or pressing **Clear** in the
panel, deletes it. Export before you close the browser.
