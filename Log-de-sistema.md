## Estructura del JSON
Al ejecutar la petición, la API retornará un JSON como el siguiente:

```JSON
{
    "Log": [
        {
            "usrname": "usuario",
            "detalle": "detalle",
            "fecha": "fecha",
            "sucursal": "sucursal"
        }
    ]
}
```

- **usrname**: nombre del usuario que realizó la acción.
- **detalle**: detalle de la acción que ejecutó el usuario.
- **fecha**: fecha en que se llevó a cabo la acción.
- **sucursal**: sucursal en la que se llevó a cabo la acción.

## Obtener el Log del sistema
GET `/v3/asistencia/auditoria/{tipo}`, retornará el log del sistema y dependiendo del valor del atributo este puede retornar el log del día, los últimos 7 días, o los últimos 30 días.

#### Paramatros
- {tipo}:
  
   - **1**: obtiene el log del día.
   - **2**: obtiene el log de los últimos 7 días.
   - **3**: obtiene el log de los últimos 30 días.
#### Ejemplos
- GET `/v3/asistencia/auditoria/1` 
- GET `/v3/asistencia/auditoria/2`
- GET `/v3/asistencia/auditoria/3`  

#### Respuesta
```JSON
{
    "Log": [
        {
            "usrname": "CARLOS_MARTINEZ",
            "detalle": "Eliminó al usuario 172357488",
            "fecha": "26/05/2017",
            "sucursal": "Casa Central"
        },
        {
            "usrname": "CARLOS_MARTINEZ",
            "detalle": "Editó el horario: HORARIO_1",
            "fecha": "26/05/2017",
            "sucursal": "Casa Central"
        },
        {
            "usrname": "STEPHANIE_SANCHEZ",
            "detalle": "Creó una marca manual en usuario rut: 172357488",
            "fecha": "26/05/2017",
            "sucursal": "Casa Central"
        }
    ]
}
```
