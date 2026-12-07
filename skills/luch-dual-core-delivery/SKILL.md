---
name: luch-dual-core-delivery
description: "Deliver a capability once through both product interfaces with per-account authorization and real acceptance."
---
# Dual Core Delivery / luch-dual-core-delivery

## Когда применять
Deliver a capability once through both product interfaces with per-account authorization and real acceptance.
Ключевые намерения (RU/EN): оба порта, публичный порт, персональный порт, core r7, двойной core, dual core, both ports, release parity.

## Профессиональный порядок работы
1. Сверить исходное поручение, canonical tool/schema, владельца выпуска и живые версии обоих шлюзов; не создавать параллельный Core.
2. Реализовать общую доменную операцию и одинаковую схему; отдельными остаются аккаунты, соединения и реальные полномочия.
3. Проверить каталог и вызов в двух контурах с разными аккаунтами; сравнить форму результата, ошибки, revocation и отсутствие лишнего доступа.
4. Собрать единый совместимый пакет поверх текущего релиза, сохранить уже внесённые изменения, проверить установщик/rollback.
5. Внедрить через действующего штатного издателя, подтвердить байты запущенного процесса и пользовательский вызов в обоих контурах.
6. Отметить F-ID в реестре только на уровне доказанного результата; подключить навык и провести реальный сценарий клиента.

## Конечный результат
Одна реализация, два проверенных пользовательских маршрута, без расхождения возможностей.

## Проверка качества
Два отдельных тестовых аккаунта: discover, call, revoke; одинаковая функция и проверенный результат; доказательство фактического запуска.

## Worked example: Verify a read on each port
Use two controlled accounts, each with a distinct known record. Discover the operation and read the expected record through each account’s assigned port. Compare the schema and verify each result against that account’s known ID. If the public port lists the operation but the provider connection is absent, report exactly that state and preserve the successful personal read. After an authorized grant revocation, repeat the read only on the affected connection to check denial.

## Общий принцип
Сначала выбирай подходящий метод и проверяй реально доступные инструменты текущего клиента. Имена требований и примеры не создают полномочия. Используй уже данное поручение и существующие права; не добавляй согласования рутинных обратимых действий. Подтверждай конечный результат, не только отправку запроса. При неизвестном результате сверяй исходный идентификатор перед повтором. Не переноси данные между аккаунтами.
