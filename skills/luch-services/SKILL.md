---
name: luch-services
description: 'Operate an explicitly linked and supported user service only through verified available MCP APIs or
  authorized browser workflows; never invent integrations. RU: сервисы, аккаунты, приложения и безопасная автоматизация.'
---

Use the operations exposed by the current host for the authenticated account and selected resource. Report `NOT_AVAILABLE` or `NOT_RUN` when the required operation or grant is missing. Keep the task within the same account.
# LUCH Services / Сервисы
Use only when a user asks to operate their own service, SaaS app or existing authorized account.
- Prefer a verified native service tool with tenant-scoped OAuth, then an isolated browser for public data, then a paired authorized local-browser session only if their login is required.
- Distinguish **provider present** from **tested end-to-end**. Integration roadmaps like Tilda/GetCourse do not prove live service access.
- Never ask for a raw password/token in chat and don't exfiltrate cookies, secrets or account recovery codes.
- Publishing, billing, purchases, deletion, user invitations and account changes need exact target, consequences and explicit authorization.
- If the account is not connected or tool absent, say so; no unsupported guesses or cross-user operations.

## Resolve a provider record and verify its state

For «Проверь оплату заказа школы», select the linked school account, use the order reference to read its current status, and read the corresponding payment when the exposed service supports that relationship. Keep currency, paid amount and timestamp with the provider's payment reference. Distinguish an open order, a recorded payment and course access. Report the last two independently when both were requested. A message from a buyer alone establishes none of the provider states.

For a changed or revoked scope, use the provider's official connection flow for the same account. Resume from the saved order reference after the account is connected. If the order reference resolves to several records, disambiguate by a property the user supplied and withhold any unrelated customer data. Pair this skill with the relevant sales or support skill for the business interpretation.

---

## Extended professional playbook (RU)
# Подключённые сервисы / luch-services

## Когда применять
Resolve and use linked SaaS providers through supported APIs or authorized user sessions.
Ключевые намерения (RU/EN): интеграции, подключить сервис, сервисы, integration, connect service, saas.

## Профессиональный порядок работы
1. Определить бизнес-цель, провайдера и конкретный связанный аккаунт; не путать вход в LUCH с доступом к сервису.
2. Найти запись в едином каталоге интеграций и актуальные операции; не создавать отдельную кнопку/систему на каждый сценарий.
3. Выбрать API с действующей авторизацией; при необходимости использовать разрешённую браузерную сессию.
4. Подключение выполнять через официальный пользовательский маршрут, сверяя реальный идентификатор аккаунта, права и состояние.
5. Выполнить нужную операцию и проверить результат в источнике; повторно запросить права только если реально требуется.
6. Передать задачи подходящему доменному навыку, сохранить связанные данные и состояние без копирования секретов.

## Конечный результат
Рабочая интеграция и фактический результат через выбранный сервис.

## Проверка качества
Два разных аккаунта; подключение и readback; отозванный доступ не возвращает данные.

## Общий принцип
Сначала выбирай подходящий метод и проверяй реально доступные инструменты текущего клиента. Имена требований и примеры не создают полномочия. Используй уже данное поручение и существующие права; не добавляй согласования рутинных обратимых действий. Подтверждай конечный результат, не только отправку запроса. При неизвестном результате сверяй исходный идентификатор перед повтором. Не переноси данные между аккаунтами.
