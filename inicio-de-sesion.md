Endpoint para que los usuarios puedan iniciar sesion, al tener exito se devuelve la informacion del usuario junton con un token para poder consumir los metodos protegidos por autenticacion

* Endpoint: api/login
* Metodo: POST
* Headers
> * Accept applications/json
* Body
> * email string required
> * password string required
* Respuesta exitosa

`{
    "success": true,
    "response": {
        "data": {
            "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9.eyJhdWQiOiI1IiwianRpIjoiNzY5YTI0NDFmN2U5Zjk3MTJjMDBjZmQwNzM5OTU0NTY3ODA4ZDJhOTQ5NmEwMWNlNWI0MDU2ZDczNDJmNzIzODhiNDA4ZWQ4YmU5MTU1YTAiLCJpYXQiOjE1OTU1NjA3ODAsIm5iZiI6MTU5NTU2MDc4MCwiZXhwIjoxNjI3MDk2NzgwLCJzdWIiOiIxIiwic2NvcGVzIjpbXX0.ap1PP0Dfd00LgdRfn1kQhB5CURR9jRmso63ZRnmj8mE1JcnCi37NMFEPz9krEA8h3OIV4_UE4H15YH9EA859Q88baJmojgaNNXeGsuRRecTjRqZU3_6biIY1duo_rnAKomL08FRrCALyQFdio3-p9gCmMQEWQX88DZ04Lc0NN65OSOD6_nPJ1fsEgxDHyEW0elfwbMgzM46BXpd0V6HSZiOI23bVDU3brr_jK6QTtXgZ33S3mQ0aNcsTgDhwTSl0HJ0UplHxS-cN7gLfazr8Xdm3SX0y5QT5RGAwcrPdGvu4R8q4_xA4gl_LiU4NZm1laYbMGmM6k7JejUShb2EcLq2kJVbogwzs9D2ObLw52aY1hXwVn6Si0TN_tr77ny41GCZOYAVhy_QgxIVhna2oNTd6BCXDVRvc9oEdy6t1VVnc3C3pQgU6jMB3fw2U8UTfdkxTouBR3nGIT6c2DcEx1C1YnZ1uwbikWpSqDSdfDMzSNgzwMVXm4pyR-JXfUIBB9lJc_suMAfEqcbyte1qvJEzW_uQF4HW10UXnGnp2iGgH0i3xmVlZrhYvmdfQ1Id5ddRUnSDnInCfcajeTKmxVp2xNPSM_QJBd4VFVH4KTZBWuchVIZNn6EWtnHEVUBhdICOHrc1Pm0cpEqY5o_I3eZcxpU2lV0zCZXwO2Z4dtnE",
            "id": 1,
            "name": "Carlos Ayau",
            "email": "ayau155@hotmail.com"
        },
        "success": {
            "message": "User login successfully.",
            "code": "user_login_login_successfully"
        }
    }
}`