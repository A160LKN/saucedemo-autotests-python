# SauceDemo Autotests (Python)

[![License: MIT](https://img.shields.io/badge/license-MIT-3d5f8a)](LICENSE)

[RU](README.md)

A training UI test suite for the [saucedemo.com](https://www.saucedemo.com/) demo shop, in Python.

The same project in Java: [saucedemo-autotests-java](https://github.com/A160LKN/saucedemo-autotests-java).

## About

- **Purpose:** A training UI test suite for a demo shop, in Python.
- **Problem it solves:** Show the same suite in two languages to compare the approaches.
- **Who it is for:** Engineers starting out in test automation.
- **Status:** Training project, complete.

## Stack

- Python 3.10+
- Selenium WebDriver 4
- pytest
- Allure Report

## What is tested

**Login**
- successful login with valid credentials;
- negative scenarios (parameterised test): wrong password, locked-out user, empty username, empty password.

**Cart**
- adding a product to the cart;
- removing a product from the cart.

## Highlights

- **Page Object** pattern with a `BasePage` base class;
- **explicit waits** (`WebDriverWait`) instead of `time.sleep`;
- the browser is created and closed in a pytest **fixture** (`conftest.py`);
- **parameterised tests** (`@pytest.mark.parametrize`);
- **Allure report** with steps (`@allure.step`), sections (`epic`, `feature`) and severity;
- a **screenshot on failure** is attached to the report automatically;
- test data lives in a separate `utils/data.py` module.

## Structure

```
├── pages          — Page Objects: site pages and actions on them
├── tests          — tests
├── utils          — test data
├── conftest.py    — browser fixture and screenshot on failure
├── pytest.ini     — pytest settings
└── requirements.txt
```

## Running

Requirements: Python 3.10+, Google Chrome, [Allure](https://allurereport.org/) to view the report.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

pytest

# headless — how the tests run in CI (GitHub Actions, on every push and daily)
HEADLESS=1 pytest

# open the Allure report
allure serve allure-results
```

## Authorship and license

© 2026 Aibol Kazbayev. The source code is available under the MIT License ([LICENSE](LICENSE)): you may use, modify and distribute it provided the copyright notice is kept. The project name and visual identity are not licensed.

Questions and suggestions — [aibolkazbayev@gmail.com](mailto:aibolkazbayev@gmail.com) · [LinkedIn](https://www.linkedin.com/in/aibolkazbayev/). Vulnerabilities — see the [security policy](https://github.com/A160LKN/.github/blob/main/SECURITY.md).
