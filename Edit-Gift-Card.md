Endpoint que permite la edición del nombre de un tipo de Gift Card, los montos iniciales no se pueden modificar, para ello habría que crear un nuevo tipo.
### URL
/v1/admin/giftcard/:id/:name.json 

### Method
PUT

### Headers
- access_token: Token de autentificación de la petición 

### Params
- :id Identificador de la Gift Card
- :name nombre de la Gift Card

### Body
No posee

### Ejemplo envio
http://loyalty.bsale.com/v1/admin/giftcard/24/Ejemplo.json

### Ejemplo respuesta
```json
{
  "code": "200",
  "data": {
    "id": 24,
    "name": "Ejemplo",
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