## Estructura del JSON
Al ejecutar la petición, la API retornará un JSON como el siguiente:

```JSON
{
    "Marcajes": [
        {
            "identificador": "id",
            "nombre_colaborador": "nombre",
            "fecha": "fecha",
            "hora": "hora",
            "tipo_marcaje": "tipo",
            "metodo_marcaje": "metodo",
            "estado_marcaje": "estado"
        }
    ]
}
```
- **identificador**: identificador único del colaborador.
- **nombre_colaborador**: nombre completo del colaborador que realizó el marcaje.
- **fecha**: fecha en la que se realizó el marcaje.
- **hora**: hora en la que se realizó el marcaje.
- **tipo_marcaje**: tipo de marcaje que se realizó (Entrada, Salida, Checkpoint o no indica).
- **metodo_marcaje**: metodo del marcaje (Biometrico, Manual o GPS).
- **estado_marcaje**: indica si el marcaje está activo o si fue eliminado.

## Obtener marcajes
GET `/v3/asistencia/marcajes/{periodo}/{id_colaborador}`, retornará los marcajes que se han realizado en el periodo, el cual puede ser el día, o los últimos 7 días, y se puede obtener los marcajes de un colaborador en específico.

#### Parametros
- **{periodo}**: Puede recibir 2 valores.
   
   - **1**: Obtiene los marcajes del día (valor por defecto si no se define el periodo).
   - **2**: Obtiene los marcajes de los últimos 7 días.

- **{id_colaborador}**: Permite obtener los marcajes de un único colaborador.

#### Ejemplos