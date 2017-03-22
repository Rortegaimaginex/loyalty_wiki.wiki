Endpoint de reporte que entrega todos los movimientos de una Gif Card.
### URL 
/v1/report/giftcard/movements/:serialNumber.json

### Method
GET

### Headers:
- access_token: Token de autentificación de la petición 

### Params
- serialNumber: Numero de serie de la Gift Card
- offset: Offset de los resultados (por defecto 0)
- limit: Límite de resultados por petición (por defecto 25, máximo 200)

### Body
No posee

### Ejemplo envío
http://loyalty.bsale.com/v1/report/giftcard/movements/rrrr11rrrr222.json?offset=0&limit=10

### Ejemplo respuesta
```json
{
  "code": "200",
  "data": {
    "movements": [
      {
        "id": 95,
        "timeStamp": "2016-12-14T03:06:56.000Z",
        "type": 0,
        "amount": 1,
        "balance": 1,
        "relatedId": 0
      }
    ]
  }
}
```