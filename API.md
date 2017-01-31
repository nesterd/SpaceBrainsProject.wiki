### **Статистика сайтов:**

по ID:  
`GET http://host:5000/base_statistic/1`  
по имени:  
`GET http://host:5000/base_statistic/lenta.ru`  

ответ:  
`HTTP/1.0 200 OK`  
`Content-Length: 109`  
`Content-Type: application/json`  
`Date: Tue, 31 Jan 2017 08:10:35 GMT`  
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
`Date: Fri, 27 Jan 2017 09:27:01 GMT`  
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
`Date: Fri, 27 Jan 2017 09:31:08 GMT`  
`Server: Werkzeug/0.11.3 Python/3.6.0`  

`{`
    `"id": 1,`
    `"name": "lenta.ru"`
`}`

Если в базе не найден такой объект:  
`HTTP/1.0 404 NOT FOUND`  
`Content-Length: 36`  
`Content-Type: application/json`  
`Date: Fri, 27 Jan 2017 09:40:20 GMT`  
`Server: Werkzeug/0.11.3 Python/3.6.0`  

`{`
    `"message": "Site not found"`
`}`

### **Создание объекта:**

по имени:  
`POST http://host:5000/person/ИмяФамилия`

ответ:  
`HTTP/1.0 201 CREATED`  
`Content-Length: 80`  
`Content-Type: application/json`  
`Date: Fri, 27 Jan 2017 12:34:21 GMT`  
`Server: Werkzeug/0.11.3 Python/3.6.0`  

`{`
    `"id": 2,`
    `"name": "ИмяФамилия"`
`}`

В случае если объект уже существует:  
`HTTP/1.0 400 BAD REQUEST`  
`Content-Length: 107`  
`Content-Type: application/json`  
`Date: Fri, 27 Jan 2017 12:40:04 GMT`  
`Server: Werkzeug/0.11.3 Python/3.6.0`  

`{`
    `"message": "A person with name 'Медведев' already exists."`
`}`
