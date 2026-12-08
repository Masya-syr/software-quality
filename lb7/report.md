# Лабораторна робота №7
## Статичний аналіз коду та автоматизація перевірок якості за допомогою
GitHub Actions
**Виконав:** Сирота Максим
**Група:** 6.1213-2
**Дата:** 08.12.2026
## Середовище тестування
- Node.js:
- npm:
- ESLint:
- Vitest:
- Репозиторій:
- Гілка: lb7
## Статичний аналіз
Файл: src/order-utils.js
| Правило | Проблема | Виправлення |
|---|---|---|
| no-unused-vars | зміна не використовується| видалення змінної|
| no-unused-vars | зміна не використовується| видалення змінної|
| no-undef |змінна не об'явлена | не вірне ім'я змінної |
| Етап | Errors | Warnings |
|---|---|---|
| До виправлення | 3 | 0 |
| Після виправлення | 0 | 0 |
## Результати тестування
| Функція | Test Data | Expected | Actual | Result |
|---|---|---|---|---|
| calculateOrderTotal | 100, 3 | 300 | 300 | ок |
| calculateOrderWithDelivery | 300, 100 | 400 | 400 | ок |
## Continuous Integration
Workflow: Code Quality
| Етап | Expected | Actual | Workflow Run (URL) |
|---|---|---|---|
| Початковий запуск | Success | Success |  https://github.com/Masya-syr/software-quality/actions/runs/48022326735|
| Контрольоване порушення | Failure | Failure | https://github.com/Masya-syr/software-quality/actions/runs/48023130623 |
| Після виправлення | Success | Success | https://github.com/Masya-syr/software-quality/actions/runs/48023559195 |
## Аналіз невдалого запуску
- Step, що завершився невдало: EsLint знайшов помилку
- Правило ESLint: no-unused-vars
- Причина порушення: зміна що не використовується
- Чому наступний Step не виконався: бо при першому порушені наступні не виконуються
- Спосіб виправлення: видалити не використаною зміну
## Висновок
Навчилися користуватися еслинт та отримали базові навички сі