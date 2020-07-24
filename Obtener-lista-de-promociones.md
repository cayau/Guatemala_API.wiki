Endpoint para obtener lista de poromociones, esposible indicar el numero de paginas y la cantidad de elementos por pagina a retornar.
Necesita token para funcionar

* Endpoint: api/get-promotions
* Metodo: POST
* Headers
> * Authorization Bearer [token]
> * Accept applications/json
* Body
> * per_page integer opcional
> * current_page integer opcional
* Respuesta exitosa

`{
    "success": true,
    "response": {
        "data": {
            "current_page": 5,
            "has_more_pages": true,
            "total": 150,
            "count": 10,
            "promotions": [
                {
                    "id": 41,
                    "title": "RxXNPr5vPf",
                    "price": 149454,
                    "address": "72 P0Pf 80-85 zona 42",
                    "latitude": 67.42284478,
                    "longitude": 63.76751271,
                    "created_at": "2020-07-23T04:35:28.000000Z",
                    "updated_at": "2020-07-23T04:35:28.000000Z"
                },
                ...
            ]
        },
        "success": {
            "message": "Promotions list successfully.",
            "code": "promotios_list_promotions_successfully"
        }
    }
}`

* Respuesta no autenticado

`{
    "message": "Unauthenticated."
}`