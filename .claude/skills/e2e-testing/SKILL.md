---
name: e2e-testing
description: Use when writing or running Playwright E2E tests for Backstage, using @backstage/e2e-test-utils, debugging flaky tests, or setting up CI test pipelines for the IDP.
---

# Backstage E2E Testing

## Overview

Playwright-based E2E testing patterns for Backstage using `@backstage/e2e-test-utils`. Covers test structure, page objects, CI integration, and handling Backstage-specific UI patterns.

## When to Activate

- Writing new E2E tests for Backstage pages
- Debugging flaky Backstage E2E tests
- Setting up CI pipeline for E2E tests
- Testing catalog, scaffolder, or search flows

## Project Configuration

The repo uses Backstage's E2E test utilities:

```typescript
// playwright.config.ts
import { defineConfig } from '@playwright/test';
import { generateProjects } from '@backstage/e2e-test-utils/playwright';

export default defineConfig({
  timeout: 60_000,
  expect: { timeout: 5_000 },
  webServer: process.env.CI ? [] : [
    { command: 'yarn start app', port: 3000, reuseExistingServer: true, timeout: 60_000 },
    { command: 'yarn start backend', port: 7007, reuseExistingServer: true, timeout: 60_000 },
  ],
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  reporter: [['html', { open: 'never', outputFolder: 'e2e-test-report' }]],
  use: {
    baseURL: process.env.PLAYWRIGHT_URL ?? (process.env.CI ? 'http://localhost:7007' : 'http://localhost:3000'),
    screenshot: 'only-on-failure',
    trace: 'on-first-retry',
  },
  projects: generateProjects(),  // Auto-discovers e2e-test folders
});
```

**Key:** `generateProjects()` discovers all packages with `e2e-test/` folders automatically.

## Running Tests

```bash
# Run all E2E tests
yarn test:e2e

# Run specific test file
npx playwright test tests/catalog.spec.ts

# Run with UI mode (debugging)
npx playwright test --ui

# Run with trace on
npx playwright test --trace on
```

**Prerequisites:** Both app (port 3000) and backend (port 7007) must be running.

## Test Structure

Place E2E tests in package-level `e2e-test/` directories:

```
packages/app/
  e2e-test/
    tests/
      catalog.spec.ts
      search.spec.ts
      scaffolder.spec.ts
    pages/
      CatalogPage.ts
      SearchPage.ts
```

## Page Object Model for Backstage

```typescript
// pages/CatalogPage.ts
import { Page, Locator, expect } from '@playwright/test';

export class CatalogPage {
  readonly page: Page;
  readonly entityTable: Locator;
  readonly searchFilter: Locator;
  readonly kindFilter: Locator;

  constructor(page: Page) {
    this.page = page;
    this.entityTable = page.locator('table');
    this.searchFilter = page.getByPlaceholder('Filter');
    this.kindFilter = page.getByTestId('catalog-filter-kind');
  }

  async goto() {
    await this.page.goto('/');
    await this.page.waitForLoadState('networkidle');
  }

  async filterByKind(kind: string) {
    await this.kindFilter.click();
    await this.page.getByRole('option', { name: kind }).click();
    await this.page.waitForLoadState('networkidle');
  }

  async searchFor(query: string) {
    await this.searchFilter.fill(query);
    await this.page.waitForLoadState('networkidle');
  }

  async expectEntityVisible(name: string) {
    await expect(this.page.getByText(name)).toBeVisible();
  }
}
```

## Common Test Scenarios

### Catalog Browse

```typescript
import { test, expect } from '@playwright/test';
import { CatalogPage } from '../pages/CatalogPage';

test.describe('Software Catalog', () => {
  test('should display entities', async ({ page }) => {
    const catalog = new CatalogPage(page);
    await catalog.goto();
    await expect(catalog.entityTable).toBeVisible();
  });

  test('should filter by kind', async ({ page }) => {
    const catalog = new CatalogPage(page);
    await catalog.goto();
    await catalog.filterByKind('Component');
    await catalog.expectEntityVisible('idp');
  });
});
```

### Entity Detail Page

```typescript
test('should show entity details', async ({ page }) => {
  await page.goto('/catalog/default/component/idp');
  await page.waitForLoadState('networkidle');

  await expect(page.getByText('About')).toBeVisible();
  await expect(page.getByText('idp')).toBeVisible();
});
```

### Search

```typescript
test('should search and find results', async ({ page }) => {
  await page.goto('/search');
  await page.getByPlaceholder('Search').fill('idp');
  await page.keyboard.press('Enter');
  await page.waitForLoadState('networkidle');

  await expect(page.getByText('idp')).toBeVisible();
});
```

## Backstage-Specific Patterns

### Wait for Backstage to Load

Backstage apps have loading spinners. Wait for them:

```typescript
async function waitForBackstageReady(page: Page) {
  // Wait for the progress bar to disappear
  await page.waitForFunction(() => {
    const progress = document.querySelector('[role="progressbar"]');
    return !progress;
  }, { timeout: 30_000 });
  await page.waitForLoadState('networkidle');
}
```

### Handle Guest Auth

With guest provider, auth happens automatically. For real providers:

```typescript
test.beforeEach(async ({ page }) => {
  await page.goto('/');
  // Guest auth resolves automatically
  await page.waitForLoadState('networkidle');
});
```

### Test Sidebar Navigation

```typescript
test('should navigate via sidebar', async ({ page }) => {
  await page.goto('/');
  await page.waitForLoadState('networkidle');

  // Click sidebar item
  await page.getByRole('link', { name: /catalog/i }).click();
  await page.waitForLoadState('networkidle');

  await expect(page).toHaveURL(/\/catalog/);
});
```

## Flaky Test Fixes

| Problem | Solution |
|---------|----------|
| Element not ready | Use `waitForLoadState('networkidle')` after navigation |
| Sidebar collapsed | Check viewport width, use `page.setViewportSize()` |
| Stale catalog data | Wait for entity refresh, use retry assertions |
| Auth race conditions | Add explicit wait after login flow |

## CI Integration

```yaml
# .github/workflows/e2e.yml
- name: Run E2E tests
  run: yarn test:e2e
  env:
    CI: true
    PLAYWRIGHT_URL: http://localhost:7007
- uses: actions/upload-artifact@v4
  if: always()
  with:
    name: e2e-test-report
    path: e2e-test-report/
```

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Tests in wrong directory | Must be in `e2e-test/` folder for `generateProjects()` to find them |
| Not starting both servers | App (3000) AND backend (7007) must be running |
| Using `waitForTimeout` | Use `waitForLoadState` or `waitForSelector` instead |
| Hardcoded URLs | Use `baseURL` from config, navigate with relative paths |
| Testing implementation details | Test user-visible behavior, use accessible selectors |
