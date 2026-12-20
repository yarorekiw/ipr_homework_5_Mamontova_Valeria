# Отчет по ДЗ 5

Я нарешал на **10**

## 4. Готовый инструмент на localhost

- `initialize`:
Команда
```
curl http://127.0.0.1:8000/mcp \
-H 'Content-Type: application/json' \
-H 'Accept: application/json, text/event-stream' \
-d '{"jsonrpc":"2.0", "id":1, "method":"initialize", "params":{"protocolVersion":"2025-11-25","capabilities":{}, "clientInfo":{"name":"client","version":"1.0"}}}'
```
Ответ:
```
{"jsonrpc":"2.0","id":1,"result":
{"capabilities":{"prompts":{"listChanged":false},
"resources":{"listChanged":false,"subscribe":false},
"tools":{"listChanged":false}},"protocolVersion":"2025-11-25",
"serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```
- `notifications/initialized`: 
Команда:
```
curl -i http://127.0.0.1:8000/mcp \
-H 'Content-Type: application/json' \
-H 'Accept: application/json, text/event-stream' \
-H 'MCP-Protocol-Version: 2025-11-25' \
-d '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```
Статус:
```
HTTP/1.1 202 Accepted
date: Sat, 19 Dec 2026 19:27:51 GMT
server: uvicorn
content-type: application/json
content-length: 0
```
- `tools/list`: 
Команда:
```
curl http://127.0.0.1:8000/mcp \
-H 'Content-Type: application/json' \
-H 'Accept: application/json, text/event-stream' \
-H 'MCP-Protocol-Version: 2025-11-25' \
-d '{"jsonrpc":"2.0","id":2, "method":"tools/list"}'
```
Ответ:
```
{"jsonrpc":"2.0", "id":2, "result":
{"tools": [{"description":"Проверить связь с сервером",
"inputSchema": {"properties":{},"type":"object","title":"pingArguments"},
"name":"ping",
"outputSchema": {"properties":{"result":{"title":"Result","type":"string"}},
"required":["result"],"type":"object","title":"pingOutput"}}]}}
```
- `tools/call`:
Команда:
```
curl http://127.0.0.1:8000/mcp \
-H 'Content-Type: application/json' \
-H 'Accept: application/json, text/event-stream' \
-H 'MCP-Protocol-Version: 2025-11-25' \
-d '{"jsonrpc":"2.0","id":3, "method":"tools/call", "params":{"name":"ping", "arguments":{}}}'
```
Ответ:
```
{"jsonrpc":"2.0","id":3,"result":
{"content":[{"text":"pong","type":"text"}],
"isError":false,
"structuredContent":{"result":"pong"}}}
```
- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы:
    Имя в `tools/list`: `"name":"ping"`

  `inputSchema":{"properties":{},"type":"object","title":"pingArguments"}`

  `"properties":{}` - пусто, значит, у объекта нет полей. Значит, в `tools/call` передаю `"arguments":{}`.
## 6. Поиск аудитории на localhost

- Вывод тестов:
```
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.001s

OK
```
![](tests.png)
- Список инструментов после регистрации поиска:
```
{"jsonrpc":"2.0","id":2,"result":
{"tools":[
{"description":"Проверить связь с сервером",
"inputSchema":{"properties":{},"type":"object","title":"pingArguments"},
"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},
"required":["result"],"type":"object","title":"pingOutput"}},
{"description":"Найти аудиторию клуба по точному идентификатору",
"inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},
"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},
"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},
"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```
- Мои вызовы для `orbit` и `ORBIT` и оба результата:

    - `orbit`
    Вызов:
    ```
    curl http://127.0.0.1:8000/mcp \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json, text/event-stream' \
    -H 'MCP-Protocol-Version: 2025-11-25' \
    -d '{"jsonrpc":"2.0","id":3, "method":"tools/call", "params":{"name":"lookup_club_room", "arguments":{"club_id":"orbit"}}}'
    ```
    Результат:
    ```
    {"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}    
    ```
    - `ORBIT`
    Вызов:
    ```
    curl http://127.0.0.1:8000/mcp \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json, text/event-stream' \
    -H 'MCP-Protocol-Version: 2025-11-25' \
    -d '{"jsonrpc":"2.0","id":4, "method":"tools/call", "params":{"name":"lookup_club_room", "arguments":{"club_id":"ORBIT"}}}'
    ```
    Результат:
    ```
    {"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
    ```
  

## 8. Контейнер на ВМ

- Мои команды сборки и запуска:

![](vm.png)

`Dockerfile`
```
  FROM python:3.14-slim
  WORKDIR /app
  COPY requirements.txt .
  RUN pip install --no-cache-dir -r requirements.txt
  COPY server.py tools.py schedule.json ./
  CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]
```

Передача `Dockerfile` на ВМ:

```
scp -i ~/.ssh/yc_hw5 Dockerfile server.py tools.py schedule.json requirements.txt .dockerignore hw5@153.51.176.34:~/starter/
```

Подключение к ВМ:
```
~/ipr/hw5/mcp_server/starter$ ssh -i ~/.ssh/yc_hw5 hw5@153.51.176.34
```

Сборка и запуск на ВМ:

```
hw5@hw5:~/starter$ sudo docker build -t club-mcp .
hw5@hw5:~/starter$ sudo docker run -d --name club-mcp -p 127.0.0.1:8000:8000 club-mcp
```

- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:

```
 hw5@hw5:~/starter$ sudo docker ps
```

Вывод

```
CONTAINER ID   IMAGE      COMMAND                  CREATED          STATUS          PORTS                      NAMES
72e7a07cd88c   club-mcp   "python server.py --…"   29 seconds ago   Up 28 seconds   127.0.0.1:8000->8000/tcp   club-mcp
```
Список инструментов:
```
hw5@hw5:~/starter$ curl http://127.0.0.1:8000/mcp \
-H 'Content-Type: application/json' \
-H 'Accept: application/json, text/event-stream' \
-H 'MCP-Protocol-Version: 2025-11-25' \
-d '{"jsonrpc":"2.0","id":2, "method":"tools/list"}'
{"jsonrpc":"2.0","id":2,"result":
{"tools":[{"description":"Проверить связь с сервером",
"inputSchema":{"properties":{},"type":"object","title":"pingArguments"},
"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},
"required":["result"],"type":"object","title":"pingOutput"}},
{"description":"Найти аудиторию клуба по точному идентификатору",
"inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},
"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},
"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},
"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

Вызов поиска:

```
hw5@hw5:~/starter$ curl http://127.0.0.1:8000/mcp \
-H 'Content-Type: application/json' \
-H 'Accept: application/json, text/event-stream' \
-H 'MCP-Protocol-Version: 2025-11-25' \
-d '{"jsonrpc":"2.0","id":3, "method":"tools/call", "params":{"name":"lookup_club_room", "arguments":{"club_id":"orbit"}}}'
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```
## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):

Клиент:
VSCode, чат в режиме Agent

Подключение:

```
ssh -i ~/.ssh/yc_hw5 -N -L 127.0.0.1:18000:127.0.0.1:8000 hw5@153.51.176.34
```

Сервер добавлен через `MCP: Add server` с типом `HTTP` и адресом `http://127.0.0.1:18000/mcp`

- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:

![](d1.png)

![](d2.png)

![](d3.png)
![](d4.png)
