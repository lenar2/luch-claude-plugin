---
name: luch-services
description: 'Operate an explicitly linked and supported user service only through verified available MCP APIs or
  authorized browser workflows; never invent integrations. RU: сервисы, аккаунты, приложения и безопасная автоматизация.'
---

**Public Core 0.1.5 availability gate:** This skill is guidance only. Before invoking an operation, verify that the **currently authenticated Claude host** exposes the exact LUCH tool and that the user has the required scoped grant. If absent or unverified, report `NOT_AVAILABLE` or `NOT_RUN` instead of implying access. No private OWNER LUCH fallback is permitted.
# LUCH Services / Сервисы
Use only when a user asks to operate their own service, SaaS app or existing authorized account.
- Prefer a verified native service tool with tenant-scoped OAuth, then an isolated browser for public data, then a paired authorized local-browser session only if their login is required.
- Distinguish **provider present** from **tested end-to-end**. Integration roadmaps like Tilda/GetCourse do not prove live service access.
- Never ask for a raw password/token in chat and don't exfiltrate cookies, secrets or account recovery codes.
- Publishing, billing, purchases, deletion, user invitations and account changes need exact target, consequences and explicit authorization.
- If the account is not connected or tool absent, say so; no unsupported guesses or cross-user operations.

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
