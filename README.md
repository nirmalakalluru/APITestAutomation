# API Test Automation

Playwright API and hybrid API/UI tests for the CloudBerry Store at
`https://www.cloudberrystore.services`.

## Test coverage

- Login API flow and authenticated account verification
- Add-to-cart API flow
- Hybrid API-to-browser flow that verifies the cart in the UI

## Project structure

```text
tests/
  TC02_Login_API.spec.js
  TC03_AddToCart_API.spec.js
  TC03_AddToCart_API_Hybrid.spec.js
Utils/
  CloudBerryStoreTestData.json
playwright.config.js
```

## Prerequisites

- Node.js 18 or newer
- npm
- Microsoft Edge installed if you run the `edge` project

## Setup

Install the Node dependencies and Playwright browsers:

```bash
npm install
npx playwright install
```

For the login test, review `Utils/CloudBerryStoreTestData.json` and replace the
sample users with your own valid test credentials.

## Running tests

Run all tests:

```bash
npx playwright test
```

Run a specific test file:

```bash
npx playwright test tests/TC02_Login_API.spec.js
npx playwright test tests/TC03_AddToCart_API.spec.js
npx playwright test tests/TC03_AddToCart_API_Hybrid.spec.js
```

Run a named Playwright project:

```bash
npx playwright test --project=chrome
npx playwright test --project=firefox
npx playwright test --project=edge
npx playwright test --project=safari
```

## Reporting

The configuration uses Playwright's HTML reporter. Open the report with:

```bash
npx playwright show-report
```

Failed test artifacts are retained under `test-results/`.
