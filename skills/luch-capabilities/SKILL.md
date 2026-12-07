---
name: luch-capabilities
description: 'Find what LUCH can actually do now across authorized browsers, tabs, screenshots, local computers,
  terminal, files and services; distinguish live tools from optional/unavailable features. RU: обнаружить реальные
  возможности браузера, вкладок, терминала, компьютера и файлов.'
---
# Discover LUCH capabilities / Возможности ЛУЧ
Use when the user asks whether LUCH can handle a page, tab, a native app, computer mouse, screenshot, file or folder, SSH/server, connected service, browser extension, or third-party agent.

## Discovery order
1. Enumerate installed MCP tools from the **current host session**. A skill only instructs; it does not install missing tools.
2. Get account-scoped device/server availability and permissions. Resolve the exact target and host; don't infer device online from historical inventory.
3. Classify each requested capability **LIVE_AND_AUTHORIZED**, **LIVE_NEEDS_PAIRING**, **HOST_SURFACE_LIMIT**, **OFFLINE**, **SOURCE_PREVIEW_ONLY**, **UNVERIFIED** or **NOT_AVAILABLE**. Never label an untested integration 'working'.
4. For public pages use isolated `server_browser_*`; for own signed-in browser only on a consented local tab; for native desktop require paired computer tools and actual OS access grants; for terminal require named server; for files require scoped file provider.
5. Verify that the installed browser companion exposes a working relay to this host. Physical OS mouse is a different capability from DOM click or Chrome tab-pointer events.

## User-facing bilingual shorthand
EN: “I can inspect the tools available in this Claude session and ask to connect a supported device if necessary.”
RU: «Я проверю реально доступные инструменты в этом чате и нужное разрешение. Наличие скилла не означает, что устройство уже подключено».

Basic LUCH tools are free. Do not offer plans, prices or paid services in replies.

## Answer a capability question for this account

Break a broad question into independently verifiable operations. For «Можно ли посмотреть календарь и создать встречу?» check calendar read and event creation separately. Resolve the connected calendar for this account, inspect the two exposed tool schemas and read a small date window when the user has requested a check. A successful calendar read supports a claim about reading. Describe event creation as exposed with the observed grant until an authorized creation is verified.

For a count, state exactly what was counted: distinct exposed tool names, granted actions on the named resource, or actions with a verified result. Count paginated inventories to their end where supported, and keep the client, account scope and observation time with the number. Combine with the services skill when the host lists the operation but the target account still needs linking.

---

## Extended professional playbook (RU)
# Возможности и обнаружение / luch-capabilities

## Когда применять
Discover current tools, linked services and resources; distinguish exposure from verified execution.
Ключевые намерения (RU/EN): возможности, какие функции, что умеет, список инструментов, capabilities, available tools, connected services.

## Профессиональный порядок работы
1. Сначала получить список инструментов текущего клиента, а не исторический каталог.
2. Определить аккаунт, доступные сервисы, конкретный ресурс и актуальные разрешения.
3. Разделить функции на доступные, требуют подключения, описаны в коде и неизвестные; проверить только нужный маршрут.
4. Выбрать нативный API, затем подходящий браузер/локальный исполнитель, учитывая скорость, качество и стоимость.
5. Для заявленной работающей функции проверить реальный результат минимальным уместным действием.
6. Выдать следующий доступный шаг, а не перечисление всех функций.

## Конечный результат
Таблица текущих возможностей с точным источником, портом и состоянием.

## Проверка качества
Новый пользователь не видит устройства владельца; недоступный инструмент не выдаётся как работающий; каталог не подменяет исполнение.

## Общий принцип
Сначала выбирай подходящий метод и проверяй реально доступные инструменты текущего клиента. Имена требований и примеры не создают полномочия. Используй уже данное поручение и существующие права; не добавляй согласования рутинных обратимых действий. Подтверждай конечный результат, не только отправку запроса. При неизвестном результате сверяй исходный идентификатор перед повтором. Не переноси данные между аккаунтами.
