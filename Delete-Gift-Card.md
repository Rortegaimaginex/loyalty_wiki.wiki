Endpoint para eliminar un tipo de Gift Card.
### URL 
/v1/admin/giftcard/:id.json 

### Method
DELETE

### Headers
- access_token: Token de autentificación de la petición 

### Params
- :id Identificador de la Gift Card

### Body
No posee

### Ejemplo envío
http://loyalty.bsale.com/v1/admin/giftcard/24.json

### Ejemplo respuesta
```json
{
  "code": "200",
  "data": "deleted"
}
```
- code: Código http de respuesta
- data: Nodo con datos de respuesta
