# SauceDemo Autotests (Python)

[![License: MIT](https://img.shields.io/badge/license-MIT-3d5f8a)](LICENSE)

[EN](README.en.md)

Учебный проект UI-автотестов для демо-магазина [saucedemo.com](https://www.saucedemo.com/) на Python.

Этот же проект на Java: [saucedemo-autotests-java](https://github.com/A160LKN/saucedemo-autotests-java).

## О проекте

- **Назначение:** учебный набор UI-автотестов для демо-магазина на Python.
- **Какую задачу решает:** показать один и тот же набор тестов на двух языках, чтобы сравнить подходы.
- **Для кого:** начинающие инженеры по автоматизации тестирования.
- **Статус:** учебный проект, завершён.

## Стек

- Python 3.10+
- Selenium WebDriver 4
- pytest
- Allure Report

## Что проверяется

**Авторизация**
- успешный вход с верными данными;
- негативные сценарии (параметризованный тест): неверный пароль, заблокированный пользователь, пустой логин, пустой пароль.

**Корзина**
- добавление товара в корзину;
- удаление товара из корзины.

## Особенности проекта

- паттерн **Page Object** с базовым классом `BasePage`;
- **явные ожидания** (`WebDriverWait`) вместо `time.sleep`;
- браузер создаётся и закрывается в **фикстуре** pytest (`conftest.py`);
- **параметризованные тесты** (`@pytest.mark.parametrize`);
- **Allure-отчёт** с шагами (`@allure.step`), разделами (`epic`, `feature`) и важностью тестов (`severity`);
- **скриншот при падении** теста автоматически прикрепляется к отчёту;
- тестовые данные вынесены в отдельный модуль `utils/data.py`.

## Структура

```
├── pages          — Page Object: страницы сайта и действия на них
├── tests          — тесты
├── utils          — тестовые данные
├── conftest.py    — фикстура браузера и скриншот при падении
├── pytest.ini     — настройки pytest
└── requirements.txt
```

## Запуск

Требования: Python 3.10+, Google Chrome, [Allure](https://allurereport.org/) для просмотра отчёта.

```bash
# создать и включить виртуальное окружение
python3 -m venv .venv
source .venv/bin/activate

# установить зависимости
pip install -r requirements.txt

# запустить тесты
pytest

# без окна браузера — так тесты идут в CI (GitHub Actions, каждый push и раз в сутки)
HEADLESS=1 pytest

# открыть Allure-отчёт
allure serve allure-results
```

## Авторство и лицензия

© 2026 Айбол Казбаев. Исходный код открыт по лицензии MIT ([LICENSE](LICENSE)): его можно использовать, изменять и распространять при сохранении уведомления об авторских правах. Название проекта и его оформление лицензией не передаются.

Вопросы и предложения — [aibolkazbayev@gmail.com](mailto:aibolkazbayev@gmail.com) · [LinkedIn](https://www.linkedin.com/in/aibolkazbayev/). Об уязвимостях — по [политике безопасности](https://github.com/A160LKN/.github/blob/main/SECURITY.md).
