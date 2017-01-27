### **Список объектов справочника:**

`GET http://host:5000/sites`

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


### **Объект по ID:**

`GET http://host:5000/site/1`

`HTTP/1.0 200 OK`  
`Content-Length: 40`  
`Content-Type: application/json`  
`Date: Fri, 27 Jan 2017 09:31:08 GMT`  
`Server: Werkzeug/0.11.3 Python/3.6.0`  

`{`
    `"id": 1,`
    `"name": "lenta.ru"`
`}`

### **Объект по имени:**

`GET http://host:5000/site/lenta.ru`

`HTTP/1.0 200 OK`  
`Content-Length: 40`  
`Content-Type: application/json`  
`Date: Fri, 27 Jan 2017 09:31:08 GMT`  
`Server: Werkzeug/0.11.3 Python/3.6.0`  

`{`
    `"id": 1,`
    `"name": "lenta.ru"`
`}`

### **Если в базе не найден такой объект:**

`HTTP/1.0 404 NOT FOUND`  
`Content-Length: 36`  
`Content-Type: application/json`  
`Date: Fri, 27 Jan 2017 09:40:20 GMT`  
`Server: Werkzeug/0.11.3 Python/3.6.0`  

`{`
    `"message": "Site not found"`
`}`