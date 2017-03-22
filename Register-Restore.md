Endpoint para registrar una restauración de saldo, asociada a un uso especifico.
### URL 
/v1/giftcard/:serial_number.json

### Mehtod
DELETE
 
### Headers
- access_token: Token de autentificación de la petición 

### Params:
- :serialNumber Numero de serie de la Gift Card

### Body
```json
{"amount": 1000, "relatedId":256, "description":"devolución"}
```
- amount: monto a restaurar
- relatedId: id de movimiento de uso (register use) que se restaura
- description: descripción de la transacción 

### Ejemplo envío
http://loyalty.bsale.com/v1/giftcard/snrr131213.json

```json
{"amount": 1000, "relatedId":317}
```
### Ejemplo respuesta
```json
{
  "code": "200",
  "data": {
    "id": 318,
    "amount": 1000,
    "balance": 25000,
    "type": 0
  }
}
```
- code: Código http de respuesta
- data: Nodo con datos de respuesta 
- id int(11): identificador del movimiento
- balance double: Saldo remanente Gift Card
- type int(2): Tipo de movimiento, 0 entrada y 1 salida
