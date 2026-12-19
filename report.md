# Отчет по ДЗ 5

Я нарешала на **8**

## 4. Готовый инструмент на localhost

- `initialize`:\
    Команда
    ```
    curl --include \
    http://127.0.0.1:8000/mcp \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json, text/event-stream' \
    -d '{
        "jsonrpc": "2.0",
        "id": 1,
        "method": "initialize",
        "params": {
        "protocolVersion": "2025-11-25",
        "capabilities": {},
        "clientInfo": {
            "name": "homework-client",
            "version": "1.0.0"
        }
        }
    }'
    ```
    Ответ сервера:\
    ``HTTP/1.1 200 OK``
    ```
    {
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "capabilities": {
        "prompts": {"listChanged": false},
        "resources": {"listChanged": false, "subscribe": false},
        "tools": {"listChanged": false}
        },
        "protocolVersion": "2025-11-25",
        "serverInfo": {
        "name": "Клубное расписание",
        "version": "0.1.0"
        }
    }
    }
    ```
    cервер обработал запрос, согласовал версию протокола MCP 2025-11-25. название сервера — «Клубное расписание», версия — 0.1.0.

- `notifications/initialized`:\
    Команда
    ```
    curl --include \
    http://127.0.0.1:8000/mcp \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json, text/event-stream' \
    -H 'MCP-Protocol-Version: 2025-11-25' \
    -d '{
        "jsonrpc": "2.0",
        "method": "notifications/initialized"
    }'
    ```
    Ответ сервера:\
    ``HTTP/1.1 202 Accepted``
    ```
    date: Sat, 19 Dec 2026 20:29:27 GMT
    server: uvicorn
    content-type: application/json
    content-length: 0
    ```
    сервер успешно принял уведомление о завершении инициализации клиента.
- `tools/list`:\
    Команда
    ```
    curl --include \
    http://127.0.0.1:8000/mcp \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json, text/event-stream' \
    -H 'MCP-Protocol-Version: 2025-11-25' \
    -d '{
        "jsonrpc": "2.0",
        "id": 2,
        "method": "tools/list",
        "params": {}
    }'
    ```
    Результат: HTTP 200 OK. Сервер вернул список доступных инструментов, содержащий ping.

    В inputSchema инструмента ping поле properties пустое (``"properties":{}``).

- `tools/call`:\
    Команда
    ```
    curl --include \
    http://127.0.0.1:8000/mcp \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json, text/event-stream' \
    -H 'MCP-Protocol-Version: 2025-11-25' \
    -d '{
        "jsonrpc": "2.0",
        "id": 3,
        "method": "tools/call",
        "params": {
        "name": "ping",
        "arguments": {}
        }
    }'
    ```
    Результат: HTTP 200 OK. Инструмент вернул pong, значение isError равно false.
- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы:\
    В ``inputSchema`` properties пустое, значит, инструмент ping не требует входных аргументов. Поэтому я передаю пустой объект ``"arguments": {}`` и в результате получаю pong.

## 6. Поиск аудитории на localhost

- Вывод тестов:
    ```
    test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
    test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
    test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
    test_ping (test_ping.PingTests.test_ping) ... ok

    ----------------------------------------------------------------------
    Ran 4 tests in 0.002s

    OK
    ```
- Список инструментов после регистрации поиска:\
    __Команда__
    ```
    curl --include \
    http://127.0.0.1:8000/mcp \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json, text/event-stream' \
    -H 'MCP-Protocol-Version: 2025-11-25' \
    -d '{
        "jsonrpc": "2.0",
        "id": 2,
        "method": "tools/list",
        "params": {}
    }'
    ```
    __Ответ сервера__
    ``HTTP/1.1 200 OK``
    ```
    {
        "jsonrpc": "2.0",
        "id": 2,
        "result": {
            "tools": [
                {
                    "description": "Проверить связь с сервером",
                    "inputSchema": {
                    "properties": {},
                    "type": "object",
                    "title": "pingArguments"
                    },
                    "name": "ping",
                    "outputSchema": {
                    "properties": {
                        "result": {
                        "title": "Result",
                        "type": "string"
                        }
                    },
                    "required": ["result"],
                    "type": "object",
                    "title": "pingOutput"
                    }
                },
                {
                    "description": "Найти аудиторию клуба по точному идентификатору",
                    "inputSchema": {
                    "properties": {
                        "club_id": {
                        "title": "Club Id",
                        "type": "string"
                        }
                    },
                    "required": ["club_id"],
                    "type": "object",
                    "title": "lookup_club_roomArguments"
                    },
                    "name": "lookup_club_room",
                    "outputSchema": {
                    "properties": {
                        "result": {
                        "title": "Result",
                        "type": "string"
                        }
                    },
                    "required": ["result"],
                    "type": "object",
                    "title": "lookup_club_roomOutput"
                    }
                }
            ]
        }
    }
    ```
    Сервер вернул список из двух инструментов: ping и lookup_club_room, то есть регистрация нового инструмента в MCP-сервере прошла успешно.


- Мои вызовы для `orbit` и `ORBIT` и оба результата:\
    __Команда__ (с идентификатором orbit)
    ```
    curl --include \
        http://127.0.0.1:8000/mcp \
        -H 'Content-Type: application/json' \
        -H 'Accept: application/json, text/event-stream' \
        -H 'MCP-Protocol-Version: 2025-11-25' \
        -d '{
            "jsonrpc": "2.0",
            "id": 4,
            "method": "tools/call",
            "params": {
            "name": "lookup_club_room",
            "arguments": {
                "club_id": "orbit"
            }
        }
    }'
    ```
    __Ответ сервера__
    ``HTTP/1.1 200 OK``
    ```
    {
        "jsonrpc": "2.0",
        "id": 4,
        "result": {
            "content": [
            {
                "text": "Б-204",
                "type": "text"
            }
            ],
            "isError": false,
            "structuredContent": {
            "result": "Б-204"
            }
        }
    }
    ```
    Результат: Б-204.\
    Инструмент успешно нашёл клуб orbit в расписании и вернул номер аудитории.\
    Значение isError равно false $\implies$ вызов завершился без ошибки.

    __Команда__ (с идентификатором ORBIT)
    ```
    curl --include \
        http://127.0.0.1:8000/mcp \
        -H 'Content-Type: application/json' \
        -H 'Accept: application/json, text/event-stream' \
        -H 'MCP-Protocol-Version: 2025-11-25' \
        -d '{
            "jsonrpc": "2.0",
            "id": 5,
            "method": "tools/call",
            "params": {
            "name": "lookup_club_room",
            "arguments": {
                "club_id": "ORBIT"
            }
        }
    }'
    ```
    __Ответ сервера__\
    ``HTTP/1.1 200 OK``
    ```
    {
        "jsonrpc": "2.0",
        "id": 5,
        "result": {
            "content": [
            {
                "text": "Клуб не найден",
                "type": "text"
            }
            ],
            "isError": false,
            "structuredContent": {
            "result": "Клуб не найден"
            }
        }
    }
    ```
    Результат: Клуб не найден.\
    Инструмент не нашёл клуб с таким id, тк поиск учитывает регистр символов. Значения orbit и ORBIT считаются разными идентификаторами.\
    Однако сам вызов инструмента завершается успешно: isError равно false.


## 8. Контейнер на ВМ

- Мои команды сборки и запуска:
- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:

## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):
- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:
