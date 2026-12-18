# Magento QA

[![CI](https://github.com/Nikolay-Chillev/magento-qa/actions/workflows/ci.yml/badge.svg)](https://github.com/Nikolay-Chillev/magento-qa/actions/workflows/ci.yml)
[![Nightly](https://github.com/Nikolay-Chillev/magento-qa/actions/workflows/nightly.yml/badge.svg)](https://github.com/Nikolay-Chillev/magento-qa/actions/workflows/nightly.yml)
[![Allure report](https://img.shields.io/badge/Allure-report-orange)](https://nikolay-chillev.github.io/magento-qa/)
[![Python 3.12](https://img.shields.io/badge/python-3.12-blue)](pyproject.toml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

Test automation for a Magento 2 e-commerce store, built the way a retail QA team would approach it: API, UI, transactional emails, accessibility and performance, all running against a disposable Docker environment and in CI.

Magento (Adobe Commerce Open Source) powers many large European online shops, so the scenarios here mirror real retail flows: catalog, cart, checkout, customer accounts and order emails.

## What is covered

| Level | Tests | What they check |
|---|---|---|
| API | 135 | REST and GraphQL: guest and customer checkout, cart and variants, coupons and promotions, Bulgarian addresses and VAT, accounts, password rules and reset, brute-force protection, access between customers, catalog search |
| UI | 40 | Playwright: guest checkout, coupons, registration and sign-in, CAPTCHA, password reset, other customers' data, search, filters and sorting, a phone-sized screen; nightly also in Firefox and WebKit |
| Email | 10 | Order confirmations, welcome and password reset emails, read from Mailpit (part of the API and UI tests) |
| Accessibility | 8 | axe-core (WCAG 2.1 A and AA) on key pages, against a baseline of known violations |
| Performance | 7 requests | k6 smoke of a shopper's path every night, with limits on the 95th percentile |
| Framework | 46 | Unit tests of the suite's own code |

Every pull request that changes code runs the suite against a fresh store (documentation-only changes skip it); every night it runs in three browsers with the performance smoke, and the [Allure report](https://nikolay-chillev.github.io/magento-qa/) is published with its history. v1.0 was released after ten nightly runs in a row without a failure.

## What was found

The [findings log](docs/findings.md) holds 19 findings: 10 in Magento itself, the rest in the Docker image, the store's configuration and the sample data. Four were reported to Magento ([#41429](https://github.com/magento/magento2/issues/41429), [#41431](https://github.com/magento/magento2/issues/41431), [#41461](https://github.com/magento/magento2/issues/41461), [#41512](https://github.com/magento/magento2/issues/41512)) and one case was added to an existing report ([#37886](https://github.com/magento/magento2/issues/37886)); Adobe confirmed two of them, the stale header and the accessibility report, and other contributors have proposed fixes for all four.

Out of scope: the admin panel UI, real payment providers, Magento's own unit and integration tests, and load testing ([test strategy](docs/test-strategy.md)).

## Environment

| Service | Image | URL |
|---|---|---|
| Magento 2.4.9 + Luma sample data | [magento2-in-a-box](https://github.com/controlaltdelete-nl/magento2-in-a-box) | http://127.0.0.1:8080 |
| Magento admin | | http://127.0.0.1:8080/admin |
| Mailpit (catches all outgoing email) | [axllent/mailpit](https://github.com/axllent/mailpit) | http://localhost:8025 |

Admin credentials are the defaults documented in the [magento2-in-a-box README](https://github.com/controlaltdelete-nl/magento2-in-a-box#readme).

## Quick start

Requirements: Docker and a Bash shell (Git Bash on Windows).

```bash
./scripts/start.sh
```

The script starts the containers and waits until the store is ready for tests: the test configuration is applied and catalog search answers. A fresh start takes about 30 seconds.

To reset the store to its initial sample data:

```bash
docker compose down
```

All state (orders, customers, configuration) lives inside the container, so every run starts from a clean store.

## Test environment

The Magento image is pinned by digest, so every run uses exactly the same build. On each start, [`docker/magento/custom-entrypoint.sh`](docker/magento/custom-entrypoint.sh) applies a few settings and data changes that deviate from the defaults on purpose:

| Setting | Default | Here | Why |
|---|---|---|---|
| Store URL | | `http://127.0.0.1:8080/` rather than `localhost` | Magento sets the cookie domain to the store's host, and WebKit refuses cookies for the single-label name `localhost`, so nobody could sign in there |
| Application mode | developer (in the image) | default | In developer mode Magento rewrites `requirejs-config.js` on every page view, so a page loaded at that moment can receive an empty file and its scripts never start |
| `system/smtp/*` | sendmail | SMTP to `mailpit:1025` | Every outgoing email lands in Mailpit, where tests can assert on it |
| `admin/security/password_lifetime` | 90 days | 0 (never expires) | The image's admin password would otherwise force a change 90 days after the image was built |
| `customer/password/password_reset_protection_type` | By IP and email | By email | All test traffic comes from one IP, so IP-based throttling would allow one reset per 10 minutes for the whole suite |
| Product stock | 100 per product | 100,000; `24-UG04` keeps 5 | Each order reserves stock and no queue consumer releases it, so repeated runs on one store would sell products out; one product stays low for the stock-limit test |
| Tax rule `Bulgarian VAT` | none for Bulgaria | 20% on taxable goods, all customer groups | Bulgarian shoppers pay VAT; prices stay net (Magento's default), so VAT is added at checkout |

The container reports healthy only after these settings are active and catalog search returns results, so `docker compose up --wait` is enough to know the store is ready.

## Development

Requirements: Python 3.12 and [uv](https://docs.astral.sh/uv/).

```bash
uv sync                                  # create .venv with all dependencies
uv run python -m pytest -m smoke         # check that the environment works
uv run python -m pytest                  # run all tests
uv run python -m pre_commit install      # lint, format and type-check on every commit
uv run python -m playwright install chromium   # browser for the UI tests
docker compose run --rm --user "$(id -u):$(id -g)" k6   # performance smoke test, about a minute
```

UI tests run headless in Chromium. Add `--headed --slowmo 300` to watch them, or `--browser firefox` / `--browser webkit` for other engines. When a UI test fails, its Allure result carries a full-page screenshot and a Playwright trace (`playwright-trace.zip`); open the trace with `uv run python -m playwright show-trace <file>` or at [trace.playwright.dev](https://trace.playwright.dev) to step through every action with DOM snapshots and network calls.

Settings default to the local Docker environment. Override them with `QA_*` environment variables or a `.env` file, see [`.env.example`](.env.example).

Commands go through `python -m` so they also work where Windows Smart App Control blocks unsigned executables inside the virtual environment. For the same reason mypy is installed from source (`no-binary-package` in `pyproject.toml`).

## Documentation

- [Test strategy](docs/test-strategy.md): scope, risks and priorities, test levels, data, merge criteria
- [Architecture decisions](docs/adr/): why Magento in a pinned image, why Python for API and UI, how the environment is configured
- [Findings](docs/findings.md): defects and risks found in the store and its environment

## Roadmap

- [x] Dockerised Magento + Mailpit environment, pinned by digest
- [x] CI on GitHub Actions: lint, type checks, tests in parallel, Allure results
- [x] API: guest checkout with a Bulgarian address, order record and confirmation email
- [x] API: cart, product variants, coupons and automatic promotions
- [x] API: coupon usage limits, including a single-use code held in two carts
- [x] API: orders to all 28 Bulgarian oblasts, required address fields, 20% VAT
- [x] API: customer registration and sign-in, password rules, welcome email
- [x] API + UI: brute-force protection, token lockout and sign-in CAPTCHA
- [x] API + UI: password reset from the email to the browser
- [x] API + UI: access control between customers and to back-office endpoints
- [x] API: GraphQL catalog search and cart, errors that arrive with HTTP 200
- [x] UI foundation (Playwright for Python): page objects, cart seeding, screenshot and trace on failure
- [x] UI: guest checkout with a Bulgarian address, verified in the back office and by email
- [x] UI: apply and cancel a coupon in the cart
- [x] UI: register, sign in and sign out
- [x] UI: search, category filters and sorting, product options to the mini-cart, on desktop and phone
- [x] Allure report on GitHub Pages, with history across runs
- [x] Nightly run: full suite, UI tests in Chromium, Firefox and WebKit
- [x] Accessibility: axe-core scans of key pages against a baseline of known violations
- [x] Performance smoke (k6), nightly
- [x] v1.0: ten nightly runs in a row without a failure, findings reviewed

Possible next steps:

- Visual regression of key pages, once the theme itself changes, for example in a move from Luma to Hyvä ([#70](https://github.com/Nikolay-Chillev/magento-qa/issues/70) explains why it is not done now)

## Notes

- Windows reserves several TCP port ranges for Hyper-V. If a port is refused, list the reserved ranges with `netsh interface ipv4 show excludedportrange protocol=tcp` and pick another one. This project uses 8080 and 8025.
- The image runs Magento in developer mode; the test environment switches it to default mode (see [Test environment](#test-environment)), so API errors no longer include stack traces ([#15](https://github.com/Nikolay-Chillev/magento-qa/issues/15)).

## License

[MIT](LICENSE)
