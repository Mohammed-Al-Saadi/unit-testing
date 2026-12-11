# E-Commerce Testing Assignment

This repository contains the implementation of the **COMP.SE.200 Software Testing** course CI assignment at Tampere University. The purpose of the assignment is to test a JavaScript utility library used in e-commerce scenarios, such as product search, filtering, shopping-cart totals, and producer product imports.

The repository combines a test plan with unit, stub-based, and integration tests. Test results are reported locally and through automated CI coverage reporting.

## Contributors

- Vikke Vähäkylä
- Mohammed Al-Saadi

## Project structure

```text
.
├── .github/workflows/tests.yml  # GitHub Actions test and coverage pipeline
├── src/
│   ├── *.js                     # Utility functions under test
│   ├── .internal/               # Lodash implementation dependencies
│   └── tests/
│       ├── *.test.js            # Unit and stub-based test suites
│       ├── shoppingCart.integration.test.js
│       └── testData/products.js # Shared product fixtures
├── coverage/                    # Generated coverage report
└── package.json
```

## Test scope

The tests cover utility behavior and e-commerce use cases, including:

- filtering products by name, category, price, contents, or producer;
- retrieving product fields and nested producer/stock data;
- mapping product names, prices, categories, and summaries;
- reducing cart contents into totals and grouping products;
- splitting product lists into chunks;
- splitting search terms and validating empty values;
- converting numeric values and integers;
- formatting product names;
- adding, removing, and recalculating items in a shopping cart.

The test suites use explicit test identifiers from the test plan, for example `FILTER-001`, `CHUNK-001`, and `REDUCE-001`.

## Test tools

- **Node.js LTS** - JavaScript runtime used locally and in CI.
- **Mocha** - test runner.
- **Chai** - assertion and behavior-validation library.
- **Testdouble** - stubbing and dependency replacement.
- **c8** - source coverage collection and reporting.
- **Coveralls** - coverage result publication.
- **GitHub Actions** - automated test execution on pushes and pull requests.

## Running the project locally

### Prerequisites

- Node.js LTS
- npm

### Install dependencies

```bash
npm ci
```

### Run all tests

```bash
npm test
```

### Run tests with coverage

```bash
npm run coverage
```

The coverage command uses `src/**/*.js` as the source scope and generates text output plus `coverage/lcov.info`. The HTML coverage report is written under `coverage/lcov-report/`.
