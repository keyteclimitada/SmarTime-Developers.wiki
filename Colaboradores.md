## Estructura del JSON
Al ejecutar la petición, la API retornará un JSON como el siguiente:

```JSON
{
    "codigo": 1,
    "ok": true,
    "resp": {
       "Colaboradores": [
           {
               "id": "identificador",
               "primer_nombre": "nombre1",
               "segundo_nombre": "nombre2",
               "apellido_paterno": "apellido1",
               "apellido_materno": "apellido2",
               "fecha_nacimiento": "fechaNacimiento",
               "correo_corporativo": "correo",
               "fecha_contrato": "fechaContratacion",
               "jornada_laboral": "jornada",
               "sucursal": "sucursal"
               "departamento": "depto",
               "rut_empresa": "rutEmp",
               "nombre_empresa": "Empresa"
           }
       ]
   }
}
```

- **id**: identificador único del colaborador.
- **primer_nombre**: primer nombre del colaborador.
- **segundo_nombre**: segundo nombre del colaborador.
- **apellido_paterno**: primera apellido del colaborador.
- **apellido_materno**: segundo apellido del colaborador.
- **fecha_nacimiento**: fecha en que está de cumpleaños el colaborador.
- **correo_corporativo**: correo del colaborador.
- **fecha_contrato**: fecha en la que fue contratao el colaborador.
- **jornada_laboral**: cantidad de horas que debe trabajar a la semana el colaborador.
- **sucursal**: sucursal a la que pertenece el colaborador.
- **departamento**: departamento al que pertenece el colaborador.
- **rut_empresa**: rut de la empresa a la que pertenece el colaborador.
- **nombre_empresa**: nombre de la empresa a la que pertenece el colaborador.

## Obtener Todos los Colaboradores
GET `v3/asistencia/colaboradores/` retornará la lista de colaboradores de su organización.

```JSON
{
    "codigo": 1,
    "ok": true,
    "resp": {
       "Colaboradores": [
           {
               "id": "11.123.456-7",
               "primer_nombre": "CARLOS",
               "segundo_nombre": "ALFONSO",
               "apellido_paterno": "MARTINEZ",
               "apellido_materno": "CASTRO",
               "fecha_nacimiento": "12/07/1970",
               "correo_corporativo": "cmartinez@ejemplo.com",
               "fecha_contrato": "15/02/2015",
               "jornada_laboral": "45.0",
               "sucursal": "Central"
               "departamento": "Cobranza",
               "rut_empresa": "11.111.111-1",
               "nombre_empresa": "Empresa de Pruebas"
           },
           {
               "id": "12.589.632-8",
               "primer_nombre": "STEPHANIE",
               "segundo_nombre": "ANDREA",
               "apellido_paterno": "SANCHEZ",
               "apellido_materno": "SOLIS",
               "fecha_nacimiento": "16/08/1971",
               "correo_corporativo": "ssanchez@ejemplo.com",
               "fecha_contrato": "10/09/2017",
               "jornada_laboral": "45.0",
               "sucursal": "Central"
               "departamento": "Ventas",
               "rut_empresa": "11.111.111-1",
               "nombre_empresa": "Empresa de Pruebas"
           },
           {
               "id": "17.235.748-8",
               "primer_nombre": "PHILLIP",
               "segundo_nombre": "ALEJANDRO",
               "apellido_paterno": "FIGUEROA",
               "apellido_materno": "VALDEZ",
               "fecha_nacimiento": "12/03/1990",
               "correo_corporativo": "pfigueroa@ejemplo.com",
               "fecha_contrato": "05/11/2017",
               "jornada_laboral": "45.0",
               "sucursal": "Central"
               "departamento": "Ventas",
               "rut_empresa": "11.111.111-1",
               "nombre_empresa": "Empresa de Pruebas"
           }
       ]
   }
}
```
