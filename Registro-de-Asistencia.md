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
- **tipo_marcaje**: tipo de marcaje que se realizó (`Entrada`, `Salida`, `Checkpoint `o `no indica`).
- **metodo_marcaje**: metodo del marcaje (`Biometrico`, `Manual `o `GPS`).
- **estado_marcaje**: indica si el marcaje está activo o si fue eliminado.

## Obtener marcajes
GET `/v3/asistencia/marcajes/{periodo}/{id_colaborador}`, retornará los marcajes que se han realizado en el periodo, el cual puede ser el día, o los últimos 7 días, y se puede obtener los marcajes de un colaborador en específico.

#### Parametros
- **{periodo}**: Puede recibir 2 valores.
   
   - **1**: Obtiene los marcajes del día (valor por defecto si no se define el periodo).
   - **2**: Obtiene los marcajes de los últimos 7 días.
   - **3**; Obtiene los marcajes de los últimos 30 días (solo para un colaborador en específico).

- **{id_colaborador}**: Permite obtener los marcajes de un único colaborador.

#### Ejemplos
GET `/v3/asistencia/marcajes/`, esta solicitud obtendrá todos los marcajes del día, el cual es equivalente a GET `/v3/asistencia/marcajes/1`, el `1` le indica a la API que el periodo por el cual debe filtrar es el día y esto obtendrá un JSON como el siguiente:

```JSON
{
    "Marcajes": [
        {
            "identificador": "11.123.456-7",
            "nombre_colaborador": "CARLOS ALFONSO MARTINEZ CASTRO",
            "fecha": "25/05/2017",
            "hora": "10:21:47",
            "tipo_marcaje": "Entrada",
            "metodo_marcaje": "Biometrico",
            "estado_marcaje": "Activa"
        },
        {
            "identificador": "12.589.632-8",
            "nombre_colaborador": "STEPHANIE ANDREA SANCHEZ SOLIS",
            "fecha": "25/05/2017",
            "hora": "09:41:50",
            "tipo_marcaje": "Entrada",
            "metodo_marcaje": "Biometrico",
            "estado_marcaje": "Activa"
        },
        {
            "identificador": "17.235.748-8",
            "nombre_colaborador": "PHILLIP ALEJANDRO FIGUEROA VALDEZ",
            "fecha": "25/05/2017",
            "hora": "10:35:44",
            "tipo_marcaje": "Entrada",
            "metodo_marcaje": "Biometrico",
            "estado_marcaje": "Activa"
        }
    ]
}
```

GET `/v3/asistencia/marcajes/2/`, esta petición obtendrá los marcajes de los últimos 7 días en un JSON como el siguiente:

```JSON
{
    "Marcajes": [
        {
            "identificador": "11.123.456-7",
            "nombre_colaborador": "CARLOS ALFONSO MARTINEZ CASTRO",
            "fecha": "23/05/2017",
            "hora": "17:51:38",
            "tipo_marcaje": "Salida",
            "metodo_marcaje": "Biometrico",
            "estado_marcaje": "Activa"
        },
        {
            "identificador": "11.123.456-7",
            "nombre_colaborador": "CARLOS ALFONSO MARTINEZ CASTRO",
            "fecha": "22/05/2017",
            "hora": "10:35:44",
            "tipo_marcaje": "Entrada",
            "metodo_marcaje": "Biometrico",
            "estado_marcaje": "Activa"
        },
        {
            "identificador": "11.123.456-7",
            "nombre_colaborador": "CARLOS ALFONSO MARTINEZ CASTRO",
            "fecha": "22/05/2017",
            "hora": "17:25:40",
            "tipo_marcaje": "Salida",
            "metodo_marcaje": "Biometrico",
            "estado_marcaje": "Activa"
        },
        {
            "identificador": "11.123.456-7",
            "nombre_colaborador": "CARLOS ALFONSO MARTINEZ CASTRO",
            "fecha": "19/05/2017",
            "hora": "10:18:42",
            "tipo_marcaje": "Entrada",
            "metodo_marcaje": "Biometrico",
            "estado_marcaje": "Activa"
        },
        {
            "identificador": "11.123.456-7",
            "nombre_colaborador": "CARLOS ALFONSO MARTINEZ CASTRO",
            "fecha": "19/05/2017",
            "hora": "16:05:38",
            "tipo_marcaje": "Salida",
            "metodo_marcaje": "Biometrico",
            "estado_marcaje": "Activa"
        },
        {
            "identificador": "11.123.456-7",
            "nombre_colaborador": "CARLOS ALFONSO MARTINEZ CASTRO",
            "fecha": "18/05/2017",
            "hora": "09:29:27",
            "tipo_marcaje": "Entrada",
            "metodo_marcaje": "Biometrico",
            "estado_marcaje": "Activa"
        },
        {
            "identificador": "11.123.456-7",
            "nombre_colaborador": "CARLOS ALFONSO MARTINEZ CASTRO",
            "fecha": "18/05/2017",
            "hora": "18:45:48",
            "tipo_marcaje": "Salida",
            "metodo_marcaje": "Biometrico",
            "estado_marcaje": "Activa"
        },
        {
            "identificador": "11.123.456-7",
            "nombre_colaborador": "CARLOS ALFONSO MARTINEZ CASTRO",
            "fecha": "17/05/2017",
            "hora": "10:21:47",
            "tipo_marcaje": "Entrada",
            "metodo_marcaje": "Biometrico",
            "estado_marcaje": "Activa"
        },
        {
            "identificador": "11.123.456-7",
            "nombre_colaborador": "CARLOS ALFONSO MARTINEZ CASTRO",
            "fecha": "17/05/2017",
            "hora": "18:30:57",
            "tipo_marcaje": "Salida",
            "metodo_marcaje": "Biometrico",
            "estado_marcaje": "Activa"
        },
        {
            "identificador": "12.589.632-8",
            "nombre_colaborador": "STEPHANIE ANDREA SANCHEZ SOLIS",
            "fecha": "23/05/2017",
            "hora": "09:35:56",
            "tipo_marcaje": "Entrada",
            "metodo_marcaje": "Biometrico",
            "estado_marcaje": "Activa"
        },
        {
            "identificador": "12.589.632-8",
            "nombre_colaborador": "STEPHANIE ANDREA SANCHEZ SOLIS",
            "fecha": "23/05/2017",
            "hora": "18:05:09",
            "tipo_marcaje": "Salida",
            "metodo_marcaje": "Biometrico",
            "estado_marcaje": "Activa"
        },
        {
            "identificador": "12.589.632-8",
            "nombre_colaborador": "STEPHANIE ANDREA SANCHEZ SOLIS",
            "fecha": "22/05/2017",
            "hora": "09:07:14",
            "tipo_marcaje": "Entrada",
            "metodo_marcaje": "GPS",
            "estado_marcaje": "Activa"
        },
        {
            "identificador": "12.589.632-8",
            "nombre_colaborador": "STEPHANIE ANDREA SANCHEZ SOLIS",
            "fecha": "22/05/2017",
            "hora": "18:26:37",
            "tipo_marcaje": "Salida",
            "metodo_marcaje": "GPS",
            "estado_marcaje": "Activa"
        },
        {
            "identificador": "12.589.632-8",
            "nombre_colaborador": "STEPHANIE ANDREA SANCHEZ SOLIS",
            "fecha": "19/05/2017",
            "hora": "09:13:42",
            "tipo_marcaje": "Entrada",
            "metodo_marcaje": "Biometrico",
            "estado_marcaje": "Activa"
        },
        {
            "identificador": "12.589.632-8",
            "nombre_colaborador": "STEPHANIE ANDREA SANCHEZ SOLIS",
            "fecha": "19/05/2017",
            "hora": "17:09:36",
            "tipo_marcaje": "Salida",
            "metodo_marcaje": "GPS",
            "estado_marcaje": "Activa"
        },
        {
            "identificador": "12.589.632-8",
            "nombre_colaborador": "STEPHANIE ANDREA SANCHEZ SOLIS",
            "fecha": "18/05/2017",
            "hora": "09:41:50",
            "tipo_marcaje": "Entrada",
            "metodo_marcaje": "Biometrico",
            "estado_marcaje": "Activa"
        },
        {
            "identificador": "12.589.632-8",
            "nombre_colaborador": "STEPHANIE ANDREA SANCHEZ SOLIS",
            "fecha": "17/05/2017",
            "hora": "11:07:50",
            "tipo_marcaje": "Entrada",
            "metodo_marcaje": "Biometrico",
            "estado_marcaje": "Activa"
        },
        {
            "identificador": "12.589.632-8",
            "nombre_colaborador": "STEPHANIE ANDREA SANCHEZ SOLIS",
            "fecha": "17/05/2017",
            "hora": "18:08:42",
            "tipo_marcaje": "Salida",
            "metodo_marcaje": "Biometrico",
            "estado_marcaje": "Activa"
        }
    ]
}
```

GET /v3/asistencia/marcajes/125896328`, o GET /v3/asistencia/marcajes/1/125896328`, obtendrá los marcajes del día del colaborador por medio de un JSON como el siguiente:

```JSON
{
    "Marcajes": [
        {
            "identificador": "12.589.632-8",
            "nombre_colaborador": "STEPHANIE ANDREA SANCHEZ SOLIS",
            "fecha": "23/05/2017",
            "hora": "09:35:56",
            "tipo_marcaje": "Entrada",
            "metodo_marcaje": "Biometrico",
            "estado_marcaje": "Activa"
        },
        {
            "identificador": "12.589.632-8",
            "nombre_colaborador": "STEPHANIE ANDREA SANCHEZ SOLIS",
            "fecha": "23/05/2017",
            "hora": "18:05:09",
            "tipo_marcaje": "Salida",
            "metodo_marcaje": "Biometrico",
            "estado_marcaje": "Activa"
        }
    ]
}
```

GET /v3/asistencia/marcajes/2/125896328`, obtendrá los marcajes de los últimos 7 días de un colaborador en específico en un JSON como el siguiente:

```JSON
{
    "Marcajes": [
        {
            "identificador": "12.589.632-8",
            "nombre_colaborador": "STEPHANIE ANDREA SANCHEZ SOLIS",
            "fecha": "23/05/2017",
            "hora": "09:35:56",
            "tipo_marcaje": "Entrada",
            "metodo_marcaje": "Biometrico",
            "estado_marcaje": "Activa"
        },
        {
            "identificador": "12.589.632-8",
            "nombre_colaborador": "STEPHANIE ANDREA SANCHEZ SOLIS",
            "fecha": "23/05/2017",
            "hora": "18:05:09",
            "tipo_marcaje": "Salida",
            "metodo_marcaje": "Biometrico",
            "estado_marcaje": "Activa"
        },
        {
            "identificador": "12.589.632-8",
            "nombre_colaborador": "STEPHANIE ANDREA SANCHEZ SOLIS",
            "fecha": "22/05/2017",
            "hora": "09:07:14",
            "tipo_marcaje": "Entrada",
            "metodo_marcaje": "GPS",
            "estado_marcaje": "Activa"
        },
        {
            "identificador": "12.589.632-8",
            "nombre_colaborador": "STEPHANIE ANDREA SANCHEZ SOLIS",
            "fecha": "22/05/2017",
            "hora": "18:26:37",
            "tipo_marcaje": "Salida",
            "metodo_marcaje": "GPS",
            "estado_marcaje": "Activa"
        },
        {
            "identificador": "12.589.632-8",
            "nombre_colaborador": "STEPHANIE ANDREA SANCHEZ SOLIS",
            "fecha": "19/05/2017",
            "hora": "09:13:42",
            "tipo_marcaje": "Entrada",
            "metodo_marcaje": "Biometrico",
            "estado_marcaje": "Activa"
        },
        {
            "identificador": "12.589.632-8",
            "nombre_colaborador": "STEPHANIE ANDREA SANCHEZ SOLIS",
            "fecha": "19/05/2017",
            "hora": "17:09:36",
            "tipo_marcaje": "Salida",
            "metodo_marcaje": "GPS",
            "estado_marcaje": "Activa"
        },
        {
            "identificador": "12.589.632-8",
            "nombre_colaborador": "STEPHANIE ANDREA SANCHEZ SOLIS",
            "fecha": "18/05/2017",
            "hora": "09:41:50",
            "tipo_marcaje": "Entrada",
            "metodo_marcaje": "Biometrico",
            "estado_marcaje": "Activa"
        },
        {
            "identificador": "12.589.632-8",
            "nombre_colaborador": "STEPHANIE ANDREA SANCHEZ SOLIS",
            "fecha": "17/05/2017",
            "hora": "11:07:50",
            "tipo_marcaje": "Entrada",
            "metodo_marcaje": "Biometrico",
            "estado_marcaje": "Activa"
        },
        {
            "identificador": "12.589.632-8",
            "nombre_colaborador": "STEPHANIE ANDREA SANCHEZ SOLIS",
            "fecha": "17/05/2017",
            "hora": "18:08:42",
            "tipo_marcaje": "Salida",
            "metodo_marcaje": "Biometrico",
            "estado_marcaje": "Activa"
        }
    ]
}

```