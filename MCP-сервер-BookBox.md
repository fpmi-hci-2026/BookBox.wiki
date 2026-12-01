# MCP-сервер BookBox

Задание 5 ЛР4. Ассистент ищет книги в учебном каталоге и проверяет наличие. Клиент запускает локальный процесс Node.js и обращается к нему по stdio. Сервер читает три записи из JSON.

| Интерфейс | Действие |
|---|---|
| `search_books` | Ищет книгу по названию или автору. Фильтр `inStockOnly` ограничивает выдачу книгами в наличии |
| `check_inventory` | По UUID книги возвращает остаток и возможность предзаказа |
| `bookbox://catalog/books` | Возвращает учебный каталог в JSON |
| `find_available_book` | Подготавливает запрос ассистенту с шагами поиска и проверки остатка |

## Запуск

В корне ветки `lab4` выполните:

```bash
npm ci
npx --yes @modelcontextprotocol/inspector@2.13.0 node scripts/lab4/mcp/server.mjs
```

Пример запроса от пользователя: «Какие книги Михаила Булгакова есть в наличии?». Вызовите `search_books` с `query: Булгаков` и `inStockOnly: true`, затем передайте UUID нужной книги в `check_inventory`.

## Демонстрация

MCP Inspector подтвердил вызовы обоих инструментов, чтение каталога из трёх книг и получение промпта с переданным названием. Поиск по Булгакову вернул две книги, остаток «Мастера и Маргариты» составил 12 экземпляров. Значение `bookId: invalid` отклонено при проверке аргументов. Строгая проверка схем прошла с нулём ошибок и предупреждений.

- [Документация и примеры на GitHub Pages](https://fpmi-hci-2026.github.io/BookBox/lab4/mcp/)
- [Протокол MCP Inspector](https://fpmi-hci-2026.github.io/BookBox/lab4/mcp/inspector-results.json)
- [Отчёт по ЛР4](https://fpmi-hci-2026.github.io/BookBox/lab4.html)
- [Сервер и учебный каталог](https://github.com/fpmi-hci-2026/BookBox/tree/lab4/scripts/lab4/mcp)
