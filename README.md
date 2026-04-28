# API-тестирование — JSONPlaceholder (Postman)

Учебный проект по тестированию REST API. Объект — публичный тестовый API [JSONPlaceholder](https://jsonplaceholder.typicode.com).

## Результаты тестирования

| Всего тестов | Passed | Failed |
|---|---|---|
| 16 | 12 | 4 |

Все 4 упавших теста — превышение времени ответа (подробнее в `bug-reports.md`).

## Покрытые эндпоинты

| Метод | Эндпоинт | Статус | Время ответа |
|-------|----------|--------|--------------|
| GET | /users | ✅ 200 OK | ⚠️ 3524ms |
| GET | /users/1 | ✅ 200 OK | ✅ 656ms |
| GET | /users/999 | ✅ 404 Not Found | ✅ ~300ms |
| POST | /users | ✅ 201 Created | ⚠️ 6488ms |
| PUT | /users/1 | ✅ 200 OK | ⚠️ 4544ms |
| DELETE | /users/1 | ✅ 200 OK | ⚠️ 16829ms |

## Как запустить

1. Установить [Postman](https://www.postman.com/downloads/)
2. Импортировать файл `jsonplaceholder-collection.json`: File → Import
3. Нажать «Run collection» для запуска всех тестов

## Инструменты

- Postman v10
- JavaScript (Postman Tests)
