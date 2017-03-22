Endpoint que busca un tipo de Gift Card.
### URL
/v1/admin/giftcard.json
 
### Method
GET

### Headers
- access_token: Token de autentificación de la petición 

### Params
- name: Nombre del tipo de Gift Card
- offset: Offset de los resultados (por defecto 0)
- limit: Límite de resultados por petición (por defecto 25, máximo 200)

### Body:
No posee

### Ejemplo envío
http://loyalty.bsale.com/v1/admin/giftcard.json?name=Prueba&limit=100&offset=1

### Ejemplo respuesta
```json
{
	"code": "200",
	"href": "/v1/admin/giftcard.json",
	"count": 24,
	"limit": 100,
	"offset": 1,
	"data": [{
		"id": 5,
		"name": "Giftcard Naviera 2",
		"amount": 50000.0,
		"createdAt": 1480707827,
		"updatedAt": 0,
		"href": "http://loyalty.bsale.com/v1/admin/giftcard/5.json"
	}],
	"previous": "http://loyalty.bsale.com/v1/admin/giftcard.json?limit=100&offset=99"
}
```
- code: Código http de respuesta
- href: Url de referencia
- count: cantidad de ítems
- limit: Limite utilizado
- offset: Offset utilizado
- data: Nodo con datos de respuesta
- id int(11): identificador de la Gift Card
- name varchar(100): Nombre de la Gift Card
- amount double: Monto de la Gift Card
- createdAt datetime: Fecha de creación en formato UNIX
- updatedAt datetime: Fecha de modificación en formato UNIX
- href varchar(200): URL Get de Gift Card
- previous: URL para registros anteriores
- next: URL para registros posteriores
