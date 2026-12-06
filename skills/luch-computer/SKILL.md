---
name: luch-computer
description: 'Operate a connected, permitted user computer: screen, pointing/click, keyboard and native apps only
  when the particular device is online and capability is verified. RU: работа с разрешённым компьютером, экраном,
  мышью и приложениями.'
---

**Public Core 0.1.5 availability gate:** This skill is guidance only. Before invoking an operation, verify that the **currently authenticated Claude host** exposes the exact LUCH tool and that the user has the required scoped grant. If absent or unverified, report `NOT_AVAILABLE` or `NOT_RUN` instead of implying access. No private OWNER LUCH fallback is permitted.

# LUCH Computer — optional local device control
Use when the user needs action inside a *paired, currently online* Mac or another permitted desktop. Distinguish remote server-browser actions from native computer mouse/keyboard/desktop automation.

1. Discover device-list, device identity and tool schemas first. Do **not** assume screen, computer-click, hotkey or keyboard operations exist just because this skill is installed.
2. Require specific device pairing, user authorization, and visible session/OS permission; don't bypass TCC/accessibility or system prompts. If several machines are online, ask/resolve the exact target; do not silently switch devices.
3. If native computer tools are exposed, prefer screenshot/observation, then bounded single action, then screenshot verification. For element clicks prefer semantic/coordinate grounding and correct display scaling; don't assume a screenshot coordinate always maps to OS coordinates.
4. For logins, payments, confidential messages, publishing and destructive modifications require explicit confirmation and preserve the human's ability to pause/revoke.
5. If mouse/keyboard APIs are unavailable in the host or device is offline, say **HOST_SURFACE_LIMIT / DEVICE_OFFLINE / NOT_VERIFIED** as appropriate; do not pretend the action happened. Native desktop and iPhone control are not generally guaranteed by first-release Core.

---

## Extended professional playbook (RU)
# Компьютер и устройства / luch-computer

## Когда применять
Operate authorized native apps, desktop controls and device media without confusing them with browser controls.
Ключевые намерения (RU/EN): компьютер, на маке, приложение на компьютере, айфон, фотографии, computer, desktop, native app, iphone.

## Профессиональный порядок работы
1. Установить конкретное устройство, доступную ОС и способ доступа; проверить, какие native операции реально разрешены.
2. Выбрать нативное управление, если задача не сводится к DOM; различать чтение интерфейса и физический указатель.
3. Перед записью найти точный объект, рабочий файл/папку и текущий контекст приложения.
4. Выполнить минимальные действия, сверить результат в приложении и независимым чтением при необходимости.
5. Сохранить пользовательские данные и активную работу; не отключать процессы и не менять настройки вне задачи.
6. Для фото/медиа использовать точный источник, не копировать ненужные личные данные.

## Конечный результат
Результат в нужном приложении на нужном устройстве; подтверждение чтением/интерфейсом.

## Проверка качества
Редактирование тестового документа и readback; закрытое приложение; независимые устройства и аккаунты.

## Общий принцип
Сначала выбирай подходящий метод и проверяй реально доступные инструменты текущего клиента. Имена требований и примеры не создают полномочия. Используй уже данное поручение и существующие права; не добавляй согласования рутинных обратимых действий. Подтверждай конечный результат, не только отправку запроса. При неизвестном результате сверяй исходный идентификатор перед повтором. Не переноси данные между аккаунтами.
