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
Сам Dockerfile находится в репозитории: [`starter/Dockerfile`](starter/Dockerfile).

В нём используется базовый образ `python:3.14-slim`, устанавливаются зависимости из `requirements.txt`, копируются файлы сервера и расписания, объявляется порт контейнера `8000`. 

Файл `.dockerignore`, исключающий ненужные файлы из контекста сборки: [`starter/.dockerignore`](starter/.dockerignore).
- _Мои команды сборки и запуска:_\
    Команда сборки Docker-образа:\
    ``sudo docker build -t clubs-mcp:1.0 .``\
    Команда запуска контейнера:
    ```
    sudo docker run -d \
    --name clubs-mcp \
    -p 127.0.0.1:8000:8000 \
    clubs-mcp:1.0
    ```
    Порт контейнера опубликован на локальном интерфейсе виртуальной машины 127.0.0.1:8000, MCP-сервер внутри контейнера слушает 0.0.0.0:8000.
- _Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:_

    Команда:
    ``sudo docker ps``\
    Вывод (результат):

    ```text
    CONTAINER ID   IMAGE           COMMAND                  CREATED          STATUS          PORTS                      NAMES
    3e0a61a1c69c   clubs-mcp:1.0   "python server.py --…"   10 seconds ago   Up 10 seconds   127.0.0.1:8000->8000/tcp   clubs-mcp
    ```

    __Проверка логов сервера.__\
    Команда:\
    ``sudo docker logs clubs-mcp``

    Вывод (результат):
    ```
    INFO:     Started server process [1]
    INFO:     Waiting for application startup.
    StreamableHTTP session manager started
    INFO:     Application startup complete.
    INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
    ```

    Логи подтверждают, что приложение успешно запустилось внутри контейнера и слушает 0.0.0.0:8000.

    __Проверка доступности HTTP-сервера.__\
    Команда:\
    ``curl -i http://127.0.0.1:8000/healthz``

    Вывод (результат):
    ```
    HTTP/1.1 200 OK
    date: Sat, 19 Dec 2026 22:56:56 GMT
    server: uvicorn
    content-length: 15
    content-type: application/json
    ```
    Тело ответа:\
    ``{"status":"ok"}``

    Маршрут /healthz вернул HTTP 200, что подтверждает доступность HTTP-сервера через опубликованный порт ВМ.

    __Инициализация MCP-клиента__\
    Команда:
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
    Вывод (результат):
    ```
    HTTP/1.1 200 OK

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
    Сервер согласовал версию протокола MCP 2025-11-25.

    __Уведомление о завершении инициализации__\
    Команда:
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
    Вывод (результат):\
    ``HTTP/1.1 202 Accepted``

    __Получение списка инструментов на ВМ__\
    Команда:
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
    Вывод (результат):
    ```
    HTTP/1.1 200 OK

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
    Сервер успешно вернул два инструмента: ping и lookup_club_room.

    ** В inputSchema инструмента lookup_club_room указан обязательный аргумент club_id типа string. Знчит, клиент должен передавать идентификатор клуба в виде строки.

    __Вызов поиска для идентификатора orbit на ВМ__\
    Команда:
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
    Вывод (результат):
    ```
    HTTP/1.1 200 OK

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
    Результат поиска: Б-204.

    Инструмент успешно нашёл клуб orbit и вернул номер аудитории. Значение isError равно false, следовательно, вызов завершился без ошибки.

    __Доп проверка id ORBIT на ВМ__\
    Команда:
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
    Вывод (результат):
    ```
    HTTP/1.1 200 OK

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
    Результат: Клуб не найден.

    То есть доп проверка подтвердила, что поиск учитывает регистр символов. Вызов инструмента завершился успешно, isError равно false.

### Вывод

MCP-сервер упакован в Docker-образ и запущен в контейнере на виртуальной машине (Yandex Cloud из дз-4).

Команда docker ps подтвердила работу контейнера clubs-mcp. По логам видно, что Uvicorn принимает соединения на 0.0.0.0:8000, а опубликованный порт ВМ привязан к 127.0.0.1:8000.

Проверка /healthz вернула HTTP 200. Инициализация MCP-клиента прошла успешно. Запрос tools/list подтвердил наличие инструментов ping и lookup_club_room.

При вызове инструмента поиска непосредственно на ВМ для идентификатора orbit была получена аудитория Б-204. Доп проверка ORBIT вернула Клуб не найден, при этом оба вызова завершились без ошибки инструмента.

Так, проверена работа MCP-сервера в Docker-контейнере на виртуальной машине.

## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):
- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:
