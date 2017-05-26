## Estructura del JSON
Al ejecutar la petición, la API retornará un JSON como el siguiente:

```JSON
{
    "Colaboradores": [
        {
            "id": "identificador",
            "primer_nombre": "nombre1",
            "segundo_nombre": "nombre2",
            "apellido_paterno": "apellido1",
            "apellido_materno": "apellido2",
            "correo_corporativo": "correo",
            "jornada_laboral": "jornada",
            "sucursal": "sucursal"
        }
    ]
}
```

- **id**: identificador único del colaborador.
- **primer_nombre**: primer nombre del colaborador.
- **segundo_nombre**: segundo nombre del colaborador.
- **apellido_paterno**: primera apellido del colaborador.
- **apellido_materno**: segundo apellido del colaborador.
- **correo_corporativo**: correo del colaborador.
- **jornada_laboral**: cantidad de horas que debe trabajar a la semana el colaborador.
- **sucursal**: sucursal a la que pertenece el colaborador.

## Obtener Todos los Colaboradores
GET `v3/asistencia/colaboradores/` retornará la lista de colaboradores de su organización.

```JSON
{
    "Colaboradores": [
        {
            "id": "11.123.456-7",
            "primer_nombre": "CARLOS",
            "segundo_nombre": "ALFONSO",
            "apellido_paterno": "MARTINEZ",
            "apellido_materno": "CASTRO",
            "correo_corporativo": "ejemplo@ejemplo.com",
            "jornada_laboral": "45.0",
            "sucursal": "Casa Central"
        }
    ]
}
```
