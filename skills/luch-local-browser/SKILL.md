---
name: luch-local-browser
description: 'Work in the user-authorized, paired local browser tab or profile when local login/session/files are
  essential; support scoped clicks, typing and page interaction. RU: работа с локальной вкладкой браузера и активной
  пользовательской сессией.'
---

Use the operations exposed by the current host for the authenticated account and selected resource. Report `NOT_AVAILABLE` or `NOT_RUN` when the required operation or grant is missing. Keep the task within the same account.

# LUCH Local Browser — user's existing sessions (optional)
Use only when the user asks to work in their own browser's logged-in profile or open tabs. Public web navigation should default to LUCH's isolated server browser to minimize exposure.

- A local tab/profile must be discovered through a live authorized paired device or LUCH Browser Extension; the skill alone does not establish browser access.
- Obtain per-site/active-tab access, keep a visible running indicator, honor pause/end session. Do not extract session cookies, passwords or authentication tokens. Never bridge between private and unrelated profiles.
- Use current available browser capabilities to inspect target, click, type, scroll or screenshot only as needed, then verify outcome. Distinguish DOM element clicks from moving the operating-system mouse cursor; native mouse control requires a separate local companion/OS grant.
- No hidden indefinite access, no bypass of browser restrictions and no automation of other users' accounts. Ask for confirmation before purchases, publication, form submissions with external effects and sensitive changes.
- If extension/companion is not installed, online or authenticated, do not invent capabilities or claim automatic cross-browser coverage. Chrome-family first; Firefox requires its own compatibility QA.

## Use the signed-in tab the user selected

For «В открытом кабинете найди статус заказа», bind the paired browser, profile and permitted tab to this task. Verify the service origin and visible workspace or shop label, then find the order by its supplied reference. Check the order page and quote only its status and update time when present. A matched title on another profile is insufficient to select it.

Prefer the tab's accessible controls or text search. If a redirect, modal or user action changes the view, reread the tab and locate the control again. When the tab is closed, inspect the same permitted scope for a replacement and confirm the account and order before resuming. A revoked site grant ends work on that site. A login prompt can be completed by the user through the host's normal flow.

---

## Extended professional playbook (RU)
# Авторизованный браузер / luch-local-browser

## Когда применять
Work in the user's already paired browser and authorized tabs, preserving sessions.
Ключевые намерения (RU/EN): локальный браузер, в моей вкладке, в опере, в хроме, local browser, my browser, logged in tab.

## Профессиональный порядок работы
1. Проверить живое парное устройство и разрешённые вкладки; использовать существующее согласие без повторного запроса.
2. Выбрать конкретную вкладку по URL, названию и задаче; не подменять профиль другим.
3. Читать DOM/accessibility раньше визуального управления, если это быстрее и точнее.
4. Внести изменения точным действием, затем сверить видимое состояние и результат на сайте.
5. Если вкладка закрыта или соединение прервано, найти актуальный разрешённый маршрут; различать тайм-аут и запрет.
6. Не раскрывать сессионные данные; не закрывать пользовательские вкладки без поручения.

## Конечный результат
Действие выполнено именно в нужной авторизованной сессии.

## Проверка качества
Работа в двух профилях, точная вкладка, подтверждение заполнения; восстановление после закрытия без изменения другой вкладки.

## Общий принцип
Сначала выбирай подходящий метод и проверяй реально доступные инструменты текущего клиента. Имена требований и примеры не создают полномочия. Используй уже данное поручение и существующие права; не добавляй согласования рутинных обратимых действий. Подтверждай конечный результат, не только отправку запроса. При неизвестном результате сверяй исходный идентификатор перед повтором. Не переноси данные между аккаунтами.
