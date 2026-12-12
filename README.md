# E2E Tests · Giassi Supermarket

**English** | [Português](README.pt-BR.md)

[![Build and Tests](https://github.com/GabrielCanarin/GabrielCanarinSalazar_Tests/actions/workflows/node.js.yml/badge.svg)](https://github.com/GabrielCanarin/GabrielCanarinSalazar_Tests/actions/workflows/node.js.yml)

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
- **CI:** GitHub Actions runs the suite on every push and keeps the HTML report as an artifact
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

## Credits

Built on top of an E2E template by Leandro Ugioni, released under the MIT License.
