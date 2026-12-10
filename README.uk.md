# Promtify Contexts для Claude

[English](README.md)

Цей тестовий каталог встановлює три скіли й підключає Claude до MCP-сервера Promtify. Після входу Claude може працювати з контекстами, до яких ти маєш доступ у вибраному робочому просторі. [Відкрити тестовий стенд Promtify](https://promtify-app-env-contexts-integration-merge.vercel.app/contexts-concept)

## Підключення у Claude Chat або Desktop

1. Відкрий [Plugins у Claude](https://claude.ai/plugins) і вибери **Add → Add marketplace → Add from a repository**.
2. Встав `https://github.com/mergerocks/promtify-contexts-test` і натисни **Sync**.
3. Відкрий **Promtify Contexts** і натисни **Add**. У розділі **Connectors** натисни **Connect**. Claude вже підставив адресу тестового MCP.
4. Натисни **Continue → Add**, увійди в Promtify, вибери свій тестовий робочий простір і підтвердь доступ. Для перегляду достатньо читання. Для збереження й оновлення додатково дозволь публікацію.

У Promtify також можна вибрати **Claude → Copy setup prompt** і вставити промпт у чат Claude для підключення. Після підключення відкрий потрібну розмову й надішли лише `/promtify-save-context`. Скіл сам підбере назву й збереже контекст приватно. Папку можна вказати окремо.

## Що можна зробити

| Скіл | Приклад запиту |
| --- | --- |
| Use | «Використай контекст про онбординг, щоб скласти план першого дня». |
| Save | `/promtify-save-context` |
| Update | «Онови контекст про онбординг рішеннями з цієї розмови й покажи зміни». |

**Безкоштовна перевірка за бажанням.** Запитай у Claude «Які контексти доступні в моєму просторі? Покажи лише назви». MCP поверне список через `list_contexts`. Якщо простір порожній, порожній список теж є успішною відповіддю.

Пряма команда на збереження, оновлення або нове завантаження витрачає один кредит робочого простору. Після збереження Claude дає посилання на контекст. Щоб спочатку переглянути чернетку, попроси про це у запиті.

## Встановлення з термінала у Claude Code

```sh
claude plugin install promtify-contexts --marketplace https://github.com/mergerocks/promtify-contexts-test.git
```

Відкрий нову сесію Claude Code, введи `/mcp`, вибери сервер Promtify й увійди у свій тестовий простір.
