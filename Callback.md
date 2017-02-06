La URL de callback está pensada para hacer una validación diferida del uso de la Gift Card, la cual se gatilla dentro de 60 minutos y consulta a la URL de la siguiente manera. 

###URL 
http://some/url?serialNumber=:serialNumber&amount=:amount&relatedId=:relatedId

###Method
GET

###Headers
No posee

###Params
- :serialNumber Numero de serie de la Gift Card
- :amount Monto de uso
- :relatedId Id de movimiento de uso de Gift Card

###Body
No posee

###Ejemplo envío
http://some/url?serialNumber=snrr131213&amount=1000&relatedId=317

###Ejemplo respuesta
```json
{
  "code": 200,
  "data": {
    "used": 0
  }
}
```
- used: determina si se utilizó o no el monto de la giftcard  (0 => False  , 1 => True). Si no se utilizó se restaura el monto automáticamente.
