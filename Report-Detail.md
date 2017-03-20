Endpoint de reporte que retorna el detalle de Gift Cards en forma individual según los filtros definidos.
###URL 
/v1/report/giftcard/details.json

### Method
GET

### Headers
- access_token: Token de autentificación de la petición 

### Params
- fromDate: Filtro de fecha desde
- toDate: Filtro de fecha hasta
- activated: Estado de activación
- withMovement: Filtro de Gift Card con movimientos
- giftcardId: Filtro por identificador de la Gift Card
- offset: Offset de los resultados (por defecto 0)
- limit: Limite de resultados por petición (por defecto 25, máximo 200)
- name: Filtro por nombre de tipo de giftcard

### Body
No posee

### Ejemplo envío
http://loyalty.bsale.com/v1/report/giftcard/details.json?fromDate=2016-12-01&toDate=2017-02-01&activated=1&withMovement=1&giftcardId=8&offset=1&limit=10

### Ejemplo respuesta
```json
{
  "code": "200",
  "href": "http://loyalty.bsale.com/v1/report/giftcard/details.json",
  "count": 24,
  "limit": 100,
  "offset": 1,
  "data": {
    "giftcards": [
      {
        "id": 8,
        "name": "Gift Card Rodrigo Cambiada",
        "serialNumber": "rrrr11",
        "amount": 10000000,
        "balance": 5,
        "createdAt": "2016-12-14 03:06:42 UTC",
        "updatedAt": "2017-01-27 20:50:34 UTC",
        "activated": 1
      }
   ],
  "previous": "http://loyalty.bsale.com/v1/report/giftcard/details.json?fromDate=2016-12-01&toDate=2017-02-01&activated=1&withMovement=1&giftcardId=8&offset=99&limit=100"
 }
}
```