---
name: luch-getcourse-sales
description: "Manage a school's sales, subscription, payment and purchased-access lifecycle using verified GetCourse state. Use for a member who paid to renew but cannot open the course, or an access period that ended early. RU: оплату за продление списали, а уроки всё ещё закрыты."
---
# GetCourse Sales Lifecycle / luch-getcourse-sales

## Когда применять
Manage a school's sales, subscription, payment and purchased-access lifecycle using verified GetCourse state.
Ключевые намерения (RU/EN): getcourse, геткурс, онлайн школа, оплатил, не выдан доступ, продление клуба, курс, student, course access, subscription.

## Профессиональный порядок работы
1. Найти точного ученика, заказ, предложение, покупку, платёж и право доступа; различать заказ, оплату и фактическое обучение.
2. Проверить сумму, срок тарифа, промокод, рассрочку и штатное состояние; не создавать дубли заказов или повторное списание.
3. При обращении по доступу найти конкретный разрыв в цепочке платёж→покупка→доступ; исправлять только в предусмотренных правилами школы случаях.
4. Для продаж использовать существующие продукты, тарифы, формы, сегменты, процессы и рассылки; проверить видимый пользователю результат на тестовых данных.
5. Для обучения учитывать реальное прохождение, задания, кураторов, обратную связь и критерии сертификата.
6. Проверить выдачу доступа, статус продления или возврата независимым чтением; сформировать отчёт по продажам и оттоку.

## Конечный результат
Подтверждённая продажа, корректный доступ или конкретно решённое обращение ученика.

## Проверка качества
Оплаченный заказ→доступ; ошибочный промокод; продление и отказ; неактивный ученик; повторная проверка не создаёт лишний заказ.

## Worked example: Restore access after a paid renewal
Two callbacks reference the same settlement for one student and one renewal. Reconcile the order, settlement, purchase and entitlement IDs. If the renewal meets the school’s terms and access is missing, apply the authorized repair once and verify the entitlement and expiry in the student record. If the purchase exists but the entitlement cannot be read, report payment verified and access unverified. A duplicate callback contributes no second renewal.

## Общий принцип
Сначала выбирай подходящий метод и проверяй реально доступные инструменты текущего клиента. Имена требований и примеры не создают полномочия. Используй уже данное поручение и существующие права; не добавляй согласования рутинных обратимых действий. Подтверждай конечный результат, не только отправку запроса. При неизвестном результате сверяй исходный идентификатор перед повтором. Не переноси данные между аккаунтами.

Use luch-school-curator for assignment feedback, teaching questions, progress and certificate criteria. Keep a paid renewal with closed lessons in GetCourse Sales. Verify the payment, its order and the learner’s current enrollment or access period before drawing a conclusion.
