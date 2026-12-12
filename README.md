# E2E Tests · Giassi Supermarket

**English** | [Português](README.pt-BR.md)

End-to-end tests for the online store of Giassi, a supermarket chain from Santa Catarina, Brazil. Written with Playwright and TypeScript, following the Page Object Model.

## What is tested

- Product search by name
- Category filters, and clearing them
- Opening a product page
- Signing up for the offers newsletter
- Quick shopping list search

## Highlights

- **Page Object Model:** element locators, page actions and test scenarios live in separate layers
- **Environment config:** base URLs come from a YAML fixture, with QA, HML and PRD switches
- **Code quality:** ESLint (Airbnb) and Prettier run before the tests
- **CI:** a GitHub Actions workflow runs the suite on demand and keeps the HTML report as an artifact
- **Reports:** HTML report with traces and screenshots of every step

## Stack

TypeScript · Playwright · Node.js · GitHub Actions · ESLint · Prettier

## Getting started

Requirements: Node.js 20 or newer.

```bash
npm install
npx playwright install
npm run ci          # clean, format, lint and run the whole suite
npm run show-report # open the HTML report
```

Test artifacts are saved in `./artifacts`. Run `npm run clean` to remove them.

## Project structure

```
src/
├── scenarios/      test scenarios
└── support/
    ├── elements/   locators for each screen
    ├── fixtures/   environment configuration
    └── pages/      actions used by the tests (Page Objects)
```

## Notes

The tests run against the live website, so some locators may need updates when the store changes its layout.

> **Status (Dec 2026):** the store's layout has changed since these tests were written, and the current locators time out. Until they are updated, the workflow runs only on demand (Actions → Build and Tests → Run workflow).

## Credits

Built on top of an E2E template by Leandro Ugioni, released under the MIT License.
