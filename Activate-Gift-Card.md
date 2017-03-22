Endpoint que permite la activación de una Gift Card, habilitando el saldo correspondiente para su utilización.
### URL 
/v1/giftcard/activation.json

### Mehtod
POST

### Headers
- access_token: Token de autentificación de la petición 

### Params
No posee

### Body
```json
{"giftcard":[{"serialNumber": "snrr131213"}]}
```
serialNumber: Numero de serie de la Gift Card

### Ejemplo envío
http://loyalty.bsale.com/v1/giftcard/activation.json
```json
{"giftcard":[{"serialNumber": "snrr131213"}]}
```
### Ejemplo respuesta
```json
{
  "code": "201",
  "data": {
    "giftcards": [
      {
        "serialNumber": "snrr131213",
        "name": "Ejemplo",
        "amount": 25000,
        "balance": 25000,
        "createdAt": 1482853474,
        "active": "true",
        "href": "http://loyalty.bsale.com/v1/movement/balance/snrr131213.json"
      }
    ]
  }
}
```
- code: Código http de respuesta
- data: Nodo con datos de respuesta
- giftcards: Arreglo de Gift Cards activadas
- serialNumber varchar(100): Numero de serie de la Gift Card
- name varchar(100): Nombre de la Gift Card
- amount double: Monto original giftcard
- balance double: Saldo remanente
- createdAt datetime: Fecha de creación de recepción
- active boolean: Estado de activación de la Gift Card
- href varchar(200): URL Get de Gift Card