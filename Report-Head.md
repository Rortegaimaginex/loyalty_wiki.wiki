Endpoint que retorna el encabezado del reporte de Gift Cards, un resumen de disponibles, vendidas, y con movimientos.
### URL 
/v1/report/giftcard.json

### Method
GET

### Headers
- access_token: Token de autentificación de la petición 

### Params
- fromDate: Filtro de fecha desde
- toDate: Filtro de fecha hasta
- giftcardId: Filtro por identificador de la Gift Card
- activated: Estado de activación
- withMovement: Filtro de Gift Card con movimientos
- name: Filtro por nombre de tipo de giftcard

### Body
No posee

### Ejemplo envío
http://loyalty.bsale.com/v1/report/giftcard.json?fromDate=2016-12-01&toDate=2017-02-01&giftcardId=7

### Ejemplo respuesta
```json
{
  "code": "200",
  "data": {
    "giftcards": [
      {
        "id": 7,
        "name": "Giftcard Naviera 4",
        "available": 4,
        "aBalance": 0,
        "aAmount": 200000,
        "sold": 8,
        "sBalance": 350001,
        "sAmount": 400000,
        "withMovements": 1,
        "wmBalance": 1,
        "wmAmount": 50000
      }
    ]
  }
}
```