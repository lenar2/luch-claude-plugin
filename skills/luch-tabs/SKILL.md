---
name: luch-tabs
description: 'Control user-authorized browser tabs and window state: list, open, activate and close only session-owned
  tabs with verification. RU: вкладки, переходы, история страниц, скриншоты и клики.'
---

Use the operations exposed by the current host for the authenticated account and selected resource. Report `NOT_AVAILABLE` or `NOT_RUN` when the required operation or grant is missing. Keep the task within the same account.
# LUCH Browser Tabs / Вкладки
For tabs/windows, prefer the host's exact exposed browser tool and the user's active authorized session.
- When using a local Browser Companion, require installation, pairing, and visible per-tab grant. A local preview alone does not prove that the connected host can issue tab commands.
- List only current granted scope and avoid showing unrelated tab URLs to an untrusted context.
- Open tabs for the execution; mark ownership, preserve human tabs and browsing history. Close only tabs created for this execution.
- Verify target after navigating, handle redirects and log-in state without reading credentials or cookies.
- Browser-level pointer clicks inside a tab are not OS-wide mouse control. Use current capability metadata and permission checks; Chrome Debugger access has a visible separate warning.
- If needed API is not in tool inventory, do not invent one: report the host limitation.

## Keep parallel tabs separate

For «Сравни две открытые карточки с одинаковым названием», list the permitted tabs in the requested window. Bind each tab ID to its origin and item reference from its URL or content. Read each by ID if supported. On a focus-only host, activate the intended tab and verify its identity immediately before reading. If two tabs remain indistinguishable, ask for the identifying item or window instead of acting on a guess.

Compare the values with their matching references. If one tab closes during the comparison, retain the verified value from the other and re-resolve the missing source within the same permitted scope. After the task, close only the temporary tabs created by this execution and leave the user's originals available for review.

---

## Extended professional playbook (RU)
# Вкладки и окна / luch-tabs

## Когда применять
Manage tab lifecycles, active target, navigation and window context.
Ключевые намерения (RU/EN): вкладки, переключи вкладку, новая вкладка, окна, tabs, switch tab, new window.

## Профессиональный порядок работы
1. Получить текущий список вкладок конкретного браузера/сеанса.
2. Различать target ID, окно, активную вкладку и URL; при повторном обращении перечитать при изменении контекста.
3. Открыть, выбрать, перезагрузить или закрыть только названную вкладку либо созданный рабочий таб.
4. После каждого перехода сверить новый URL/заголовок и готовность нужного элемента, не полагаться на задержку по умолчанию.
5. При параллельной работе вести независимые target ID, не использовать активное окно как глобальный источник истины.

## Конечный результат
Правильная вкладка с ожидаемой страницей; сохранённое состояние остальных.

## Проверка качества
Два окна, одинаковые заголовки, закрытый таб; переключение не затрагивает другую задачу.

## Общий принцип
Сначала выбирай подходящий метод и проверяй реально доступные инструменты текущего клиента. Имена требований и примеры не создают полномочия. Используй уже данное поручение и существующие права; не добавляй согласования рутинных обратимых действий. Подтверждай конечный результат, не только отправку запроса. При неизвестном результате сверяй исходный идентификатор перед повтором. Не переноси данные между аккаунтами.
