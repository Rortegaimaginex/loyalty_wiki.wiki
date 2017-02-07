Endpoint que busca un tipo de Gift Card.
###URL
/v1/admin/giftcard.json
 
###Method
GET

###Headers
- access_token: Token de autentificación de la petición 

###Params
- name: Nombre del tipo de Gift Card
- offset: Offset de los resultados (por defecto 0)
- limit: Límite de resultados por petición (por defecto 25, máximo 200)

###Body:
No posee

###Ejemplo envío
https://mmunozha-mmunozha.c9users.io/v1/admin/giftcard.json?name=Prueba&limit=100&offset=1

###Ejemplo respuesta
```json
{
  "code": "200",
  "data": {
    "id": 24,
    "name": "prueba completa",
    "amount": 25000,
    "createdAt": 1482345556,
    "updatedAt": 1482345556,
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
- href varchar(200): URL Get de Gift Card
