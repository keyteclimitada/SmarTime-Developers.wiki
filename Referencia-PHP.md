## Peticiones
Para realizar las peticiones, es necesario enviar en la cabecera la clave de autorización de la API y la instancia de la empresa.

#### Petición GET
Código Curl en PHP

```PHP
//FUNCIÓN PARA OBTENER EL LOG DEL SISTEMA
    private function getLog($periodo){
        $cabeceras = array(
            "Authorization" => claveApi,
            "Instancia" => instancia
        );

        $url = "http://api.keycloud.cl/v3/asistencia/auditoria/".$periodo;

        $ch = curl_init();
        /*INICIO TRASPASO DE INFORMACIÓN POR GET USANDO CURL*/
        curl_setopt($ch, CURLOPT_URL, $url);
        curl_setopt($ch, CURLOPT_HTTPHEADER, $cabeceras);
        curl_setopt($ch, CURLOPT_RETURNTRANSFER, TRUE);
        curl_setopt($ch, CURLOPT_SSL_VERIFYPEER, FALSE);
        /*FIN TRASPASO DE INFORMACIÓN POR GET USANDO CURL*/
        //SE EJECUTA LA TRANSACCIÓN
        $response = curl_exec($ch);
        curl_close($ch);

        //SE RETORNA EL RESULTADO
        return $response;
    }
```