---
name: luch-server
description: 'Inspect an authorized server and execute bounded low-risk diagnostic commands through LUCH. RU: команды
  сервера, SSH и терминальные задачи.'
---

**Public Core 0.1.5 availability gate:** This skill is guidance only. Before invoking an operation, verify that the **currently authenticated Claude host** exposes the exact LUCH tool and that the user has the required scoped grant. If absent or unverified, report `NOT_AVAILABLE` or `NOT_RUN` instead of implying access. No private OWNER LUCH fallback is permitted.

Use server operations only for a server explicitly owned or authorized by the requesting user.

- Identify the exact paired server using the current device/server list. Do not assume the LUCH internal control server is the user's server.
- Read status and health before an operation. Start with harmless bounded diagnostics, such as an `echo` or listing a known test directory.
- If tool schemas expose safe argv execution, pass structured arguments, fixed working directory and timeout; do not include secrets or run pasted remote commands blindly.
- Never restart production, change firewalls, install services, alter DNS, shut down a node, or attempt failover from an ambiguous user instruction. Such changes require exact scope and a rollback plan.
- For ambiguous acknowledgment, use job receipts/status if supported; never replay a potentially state-changing operation blindly.
- A visible service response does **not** prove high availability or failover. Report availability claims only after independent tests.

---

## Extended professional playbook (RU)
# Серверы и исполнение / luch-server

## Когда применять
Run authorized server operations on the correct host, with reproducible checks and verified release results.
Ключевые намерения (RU/EN): сервер, aws, терминал, деплой, docker, systemd, server, terminal, deploy.

## Профессиональный порядок работы
1. Сверить точный сервер, текущий релиз, доступный исполнитель и цель команды.
2. Для диагностики читать только необходимые метрики, процессы, версии и конфигурацию без секретов.
3. Для изменения использовать существующий штатный release/terminal маршрут, проверив соответствие исходного состояния и затронутые компоненты.
4. Команда должна быть конечной, с ограниченным выводом, кодом завершения и идентификатором задачи.
5. Сверить запущенный процесс/версию и пользовательский HTTP или API после изменений, не только файлы.
6. При отказе административного права не обходить его через другой ресурс; сохранить готовый пакет и точную причину.

## Конечный результат
Проверенный выпуск или диагностический результат с исходным и конечным состоянием.

## Проверка качества
Неверный preimage не перезаписывается; успешная установка подтверждена процессом и HTTPS; недоступное право классифицировано.

## Общий принцип
Сначала выбирай подходящий метод и проверяй реально доступные инструменты текущего клиента. Имена требований и примеры не создают полномочия. Используй уже данное поручение и существующие права; не добавляй согласования рутинных обратимых действий. Подтверждай конечный результат, не только отправку запроса. При неизвестном результате сверяй исходный идентификатор перед повтором. Не переноси данные между аккаунтами.
