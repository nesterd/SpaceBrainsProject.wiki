### **Список ресурсов:**

`/sites` - список всех сайтов  
`/site/<id>` - один из сайтов, где <id> это номер в базе (Int)  
`/site/<name>` - один из сайтов, где <name> его название (Str)  
`/persons` - список всех личностей  
`/person/<id>` - личность, где <id> это номер в базе (Int)  
`/person/<name>` - личность, где <name> имя/фамилия (Str)  
`/keywords` - список ключевых слов поиска  
`/keyword/<id>` - ключевое слово, где <id> это номер в базе (Int)  
`/keyword/<name>` - ключевое слово, где <name> текстовое значение (Str)  
`/base_statistic` - статистика краулера  
`/auth` - аутентификация пользователя  
`/register` - регистрация пользователя  

### **Статистика сайтов:**

по ID:  
`GET http://host:5000/base_statistic/1`  
по имени:  
`GET http://host:5000/base_statistic/lenta.ru`  

ответ:  
`HTTP/1.0 200 OK`  
`Content-Length: 109`  
`Content-Type: application/json`  
`Date: Thu, 1 Jan 1970 00:00:00 GMT`  
`Server: Werkzeug/0.11.15 Python/3.6.0`  

`{`
    `"site": "lenta.ru",`
    `"total_count": 1,`
    `"total_count_not_round": 4,`
    `"total_count_round": 0`
`}`
  
### **Список объектов справочника:**

`GET http://host:5000/sites`

ответ:  
`HTTP/1.0 200 OK`  
`Content-Length: 97`  
`Content-Type: application/json`  
`Date: Thu, 1 Jan 1970 00:00:00 GMT`  
`Server: Werkzeug/0.11.3 Python/3.6.0`  

`{`
    `"sites": [`
        `{`
            `"id": 1,`
            `"name": "lenta.ru"`
        `},`
        `{`
            `"id": 2,`
            `"name": "rbk.ru"`
        `}`
    `]`
`}`


### **Информация об объекте**

по ID:  
`GET http://host:5000/site/1`  
по имени:  
`GET http://host:5000/site/lenta.ru`  

ответ:  
`HTTP/1.0 200 OK`  
`Content-Length: 40`  
`Content-Type: application/json`  
`Date: Thu, 1 Jan 1970 00:00:00 GMT`  
`Server: Werkzeug/0.11.3 Python/3.6.0`  

`{`
    `"id": 1,`
    `"name": "lenta.ru"`
`}`

Если в базе не найден такой объект:  
`HTTP/1.0 404 NOT FOUND`  
`Content-Length: 36`  
`Content-Type: application/json`  
`Date: Thu, 1 Jan 1970 00:00:00 GMT`  
`Server: Werkzeug/0.11.3 Python/3.6.0`  

`{`
    `"message": "Site not found"`
`}`

### **Создание объекта:**

по имени:  
`POST http://host:5000/person/Имя`

ответ:  
`HTTP/1.0 201 CREATED`  
`Content-Length: 80`  
`Content-Type: application/json`  
`Date: Thu, 1 Jan 1970 00:00:00 GMT`  
`Server: Werkzeug/0.11.3 Python/3.6.0`  

`{`
    `"id": 2,`
    `"keywords": []`
    `"name": "Имя"`
`}`

В случае если объект уже существует:  
`HTTP/1.0 400 BAD REQUEST`  
`Content-Length: 107`  
`Content-Type: application/json`  
`Date: Thu, 1 Jan 1970 00:00:00 GMT`  
`Server: Werkzeug/0.11.3 Python/3.6.0`  

`{`
    `"message": "A person with name 'Медведев' already exists."`
`}`

### **Редактирование объекта:**

по ID:  
`PUT http://host:5000/person/2` `Content-Type: application/json {"name":"Фамилия"}`

ответ:  
`HTTP/1.0 200 OK`  
`Content-Length: 80`  
`Content-Type: application/json`  
`Date: Thu, 1 Jan 1970 00:00:00 GMT`  
`Server: Werkzeug/0.11.3 Python/3.6.0`  

`{`
    `"id": 2,`
    `"keywords": []`
    `"name": "Фамилия"`
`}`

### **Удаление объекта:**

по ID:  
`DELETE http://host:5000/person/2`  
по имени:  
`DELETE http://host:5000/person/имя`

ответ:  
`HTTP/1.0 200 OK`  
`Content-Length: 36`  
`Content-Type: application/json`  
`Date: Thu, 1 Jan 1970 00:00:00 GMT`  
`Server: Werkzeug/0.11.3 Python/3.6.0`  

`{`  
    `"message": "Person deleted"`  
`}`

### **Авторизация:**

Используется JWT авторизация.  
Для получения ключа необходимо сделать так:  
`POST http://host:5000/auth` `Content-Type: application/json {"username":"someUser", "password":"secretWord"}`

в ответе будет ключ:  
`HTTP/1.0 200 OK`  
`Content-Length: 36`  
`Content-Type: application/json`  
`Date: Thu, 1 Jan 1970 00:00:00 GMT`  
`Server: Werkzeug/0.11.3 Python/3.6.0`  

`{`  
    `"access_token": "ключ"`  
`}`

его необходимо передавать в заголовке запросов в виде:  
`Authorization:'JWT ключ'`  