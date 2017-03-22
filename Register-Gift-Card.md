Endpoint de registro para una nueva Gift Card, en este proceso se enlaza un tipo de Gift Card a un numero de serie, para que así quede disponible para la venta (activación).
### URL 
/v1/admin/giftcard/reception.json

### Method
POST

### Headers
- access_token: Token de autentificación de la petición 

### Params
No posee

### Body
```json
{"giftcard":[{"id": "24","serialNumber": "snrr131213"}]}
```
- id: identificador de la Gift Card
- serialNumber: Numero de serie de la Gift Card

### Ejemplo envío
http://loyalty.bsale.com/v1/admin/giftcard/reception.json
```json
{"giftcard":[{"id": "24","serialNumber": "snrr131213"}]}
```

### Ejemplo respuesta
```json
{
  "code": "201",
  "data": [
    {
      "serialNumber": "snrr131213",
      "amount": 25000,
      "balance": 0,
      "createdAt": 0,
      "active": "false",
      "href": "http://loyalty.bsale.com/v1/movement/balance/snrr131213.json"
    }
  ]
}
```
- code: Código http de respuesta
- data: Nodo con datos de respuesta
- serialNumber varchar(100): Numero de serie de la Gift Card
- amount double: Monto original giftcard
- balance double: Saldo remanente
- createdAt datetime: Fecha de creación de recepción en formato UNIX
- active boolean: Estado de activación de la Gift Card
- href varchar(200): URL Get del balance de la Gift Card
