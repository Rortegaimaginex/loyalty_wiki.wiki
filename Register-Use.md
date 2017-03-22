Endpoint para registrar el uso de saldo de una Gift Card, se puede utilizar el parámetro callback para realizar una validación del uso final.
### URL 
/v1/giftcard/:serial_number.json

### Method
POST

### Headers
- access_token: Token de autentificación de la petición 

### Params
- :serialNumber Numero de serie de la Gift Card

### Body
```json
{"amount": 1000, "callback": "http://some/url", "description":"Venta 4532"}
```
- amount: monto a usar
- callback: url de consulta de uso (opcional, [más detalles](https://github.com/gmontero/bsale_loyalty_api/wiki/Callback))
- description: descripción de la transacción 

### Ejemplo envío
http://loyalty.bsale.com/v1/giftcard/snrr131213.json
```json
{"amount": 1000, "callback": "http://some/url"}
```

### Ejemplo respuesta
```json
{
  "code": "200",
  "data": {
    "id": 317,
    "amount": 1000,
    "balance": 24000,
    "type": 1
  }
}
```
- code: Código http de respuesta
- data: Nodo con datos de respuesta 
- id int(11): identificador del movimiento
- balance double: Saldo remanente Gift Card
- type int(2): Tipo de movimiento, 0 entrada y 1 salida