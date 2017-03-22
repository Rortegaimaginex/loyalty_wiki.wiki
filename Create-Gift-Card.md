Endpoint que permite la creación de los distintos tipos de Gift Cards, definiendo su nombre y monto.
### URL
/v1/admin/giftcard.json 

### Method 
POST

### Headers 
- access_token: Token de autentificación de la petición 

### Params 
No posee

### Body 
```json 
{ "name" : "name", "amount": 0 } 
```

name: Nombre de la Gift Card
amount: monto de la Gift Card

### Ejemplo envío
http://loyalty.bsale.com/v1/admin/giftcard.json
```json
{ "name" : "prueba completa", "amount": 25000 }
```
### Ejemplo respuesta
```json
{
  "code": "200",
  "data": {
    "id": 24,
    "name": "prueba completa",
    "amount": 25000,
    "createdAt": 0,
    "updatedAt": 0,
    "href": "http://loyalty.bsale.com/v1/admin/giftcard/24.json"
  }
}
```

- code: Código http de respuesta
- data: Nodo con datos de respuesta
- id int(11): identificador de la Gift Card
- name varchar(100): Nombre de la Gift Card
- amount double: Monto de la Gift Card
- createdAt datetime: Fecha de creación en formato UNIX
- updatedAt datetime: Fecha de modificación en formato UNIX
- href varchar(100): URL Get de Gift Card