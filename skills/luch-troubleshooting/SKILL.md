---
name: luch-troubleshooting
description: 'Diagnose LUCH authorization, connection, device routing and host-surface failures without bypassing
  security. RU: диагностика OAuth, сервера, браузера и офлайн-устройств.'
---

Classify before changing state:

1. **Host surface:** Confirm Claude actually exposes the requested MCP tool and that its plugin/connector is enabled. A missing tool may be a Claude-client limitation.
2. **Authentication:** A GET to the Streamable HTTP MCP path may return `405`. An anonymous MCP action returning `401` is expected. OAuth metadata should be discoverable; user consent and an authenticated first tool call are required for end-to-end success.
3. **Device:** Check current online state, not historical last-known inventory. Confirm the requested device, its permissions and installed companion.
4. **Routing:** Inspect whether the isolated server browser is queued, active, expired, or failed. Free a session only if it belongs to this task.
5. **Side effect:** Compare the tool result to an observable target result; request human confirmation for write operations with significant consequences.

Never disable auth, try borrowed credentials, direct connections around LUCH grants, or claim every plugin or host is available. Ask the user to authenticate in the **official Claude/host browser UI**; never request passwords in chat. If an access error persists, provide the exact stage that failed and safe next action.

## Trace a failure to the first failed step

For «У меня всё ещё не открывается сайт», use the actual URL, device, browser and expected first visible element from the request. On that authorized surface, observe the error or time to usable content and note the local time. If an independent isolated browser is useful, repeat the same public read once and label the second location. Distinguish failure to connect, a provider sign-in redirect, a loaded error page and a page that renders without the expected control.

Choose a recovery tied to the first failure: reconnect the same expired session, use an updated tab reference, or wait on an already accepted job as appropriate. For a lost write acknowledgment, read the original resource or job ID. After recovery, rerun the user's original observation and report its outcome. If access to that device is missing, identify the route actually measured and leave device-specific resolution open.

---

## Extended professional playbook (RU)
# Диагностика и восстановление / luch-troubleshooting

## Когда применять
Identify the concrete cause of a failure and recover using the fastest authorized route.
Ключевые намерения (RU/EN): ошибка, не работает, зависает, не открывается, timeout, troubleshoot, failure.

## Профессиональный порядок работы
1. Зафиксировать наблюдаемый симптом, время, точный интерфейс/ID и ожидаемый результат.
2. Отделить сеть, браузер, устройство, backend, авторизацию, провайдера и реальное состояние операции.
3. Сравнить один свежий запрос или воспроизведение с контрольным маршрутом, не делать лишнюю серию одинаковых проверок.
4. Устранить установленную причину либо использовать действующий разрешённый обходной рабочий путь, не обходя отказ доступа.
5. После исправления повторить первоначальный пользовательский сценарий и проверить результат/задержку.
6. Зафиксировать известное решение для повторного применения; если проблема ещё открыта, назвать конкретную зависимость.

## Конечный результат
Воспроизведённый и устранённый дефект либо доказанный ограничитель с выполненной доступной частью.

## Проверка качества
Сетевой сбой, отказ права и потерянная квитанция различаются; восстановление не дублирует действие.

## Общий принцип
Сначала выбирай подходящий метод и проверяй реально доступные инструменты текущего клиента. Имена требований и примеры не создают полномочия. Используй уже данное поручение и существующие права; не добавляй согласования рутинных обратимых действий. Подтверждай конечный результат, не только отправку запроса. При неизвестном результате сверяй исходный идентификатор перед повтором. Не переноси данные между аккаунтами.
