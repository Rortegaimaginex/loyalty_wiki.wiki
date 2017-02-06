Endpoint que obtiene el saldo remanente de una Gift Card.
###URL 
/v1/giftcard/balance/:serial_number.json

###Method
GET

###Headers
- access_token: Token de autentificación de la petición 

###Params
- :serialNumber Numero de serie de la Gift Card

###Body
No posee

###Ejemplo envío
http://loyalty.bsale.com/v1/giftcard/balance/snrr131213.json

###Ejemplo respuesta
```json
{
  "code": "200",
  "data": {
    "serialNumber": "snrr131213",
    "name": "Ejemplo",
    "amount": 25000,
    "balance": 25000,
    "createdAt": 1482853474,
    "active": "true",
    "href": "http://loyalty.bsale.com/v1/movement/balance/snrr131213.json"
  }
}
```
- code : Código http de respuesta
- data : Nodo con datos de respuesta
- serialNumber varchar(100): Numero de serie de la Gift Card
- name varchar(100): Nombre de la Gift Card
- amount double: Monto de la Gift Card
- balance double: Saldo remanente
- createdAt datetime: Fecha de creación de recepción en formato UNIX
- active boolean:  Estado de activación de la Gift Card
- href varchar(200): URL Get del balance de la Gift Card
