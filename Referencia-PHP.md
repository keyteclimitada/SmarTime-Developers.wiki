## Peticiones
Para realizar las peticiones, es necesario enviar en la cabecera la clave de autorización de la API y la instancia de la empresa.

#### Petición GET
Código Curl en PHP

```PHP
    //función para obtener el log del sistema
    private function getLog($periodo){
        
        $cabeceras = array(
            //clave de autorización API
            "Authorization" => claveApi,
            //instancia de la empresa
            "Instancia" => instancia
        );

        //url de petición
        $url = "http://api.keycloud.cl/v3/asistencia/auditoria/".$periodo;

        $ch = curl_init();
        /*inicio traspaso de información por GET usando CURL*/
        curl_setopt($ch, CURLOPT_URL, $url);
        curl_setopt($ch, CURLOPT_HTTPHEADER, $cabeceras);
        curl_setopt($ch, CURLOPT_RETURNTRANSFER, TRUE);
        curl_setopt($ch, CURLOPT_SSL_VERIFYPEER, FALSE);
        /*fin traspaso de información por GET usando CURL*/

        //se ejecuta la petición
        $response = curl_exec($ch);
        //se cierra el proceso
        curl_close($ch);

        //se retorna el resultado
        return $response;
    }
```