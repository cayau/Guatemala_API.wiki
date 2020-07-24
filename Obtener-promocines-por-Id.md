Endpoint para obtener la informacion de una promocio por su ID.
Necesita token para funcionar

* Endpoint: api/get-promotion-by-id
* Metodo: POST
* Headers
> * Authorization Bearer [token]
> * Accept applications/json
* Body
> * promotions_id integer required
* Respuesta exitosa

`{
    "success": true,
    "response": {
        "data": {
            "promotion": {
                "id": 1,
                "title": "d2XfRbk9uI",
                "price": 242487,
                "address": "34 uKfh 58-47 zona 36",
                "latitude": 98.61630212,
                "longitude": 93.51578029,
                "created_at": "2020-07-23T04:35:28.000000Z",
                "updated_at": "2020-07-23T04:35:28.000000Z"
            }
        },
        "success": {
            "message": "Promotion by id successfully.",
            "code": "promotio_by_id_promotion_successfully"
        }
    }
}`

* Respuesta no autenticado

`{
    "message": "Unauthenticated."
}`