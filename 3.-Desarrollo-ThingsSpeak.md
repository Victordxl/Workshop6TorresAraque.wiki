Explicación ThingsSpeak

Primero se tuvo que crear una cuenta de MathWorks para poder usar ThingSpeak. Posteriomente se creo un canal con las siguientes configuraciones:
<img width="585" alt="Captura de pantalla 2023-05-06 a la(s) 23 06 41" src="https://user-images.githubusercontent.com/65318375/236657153-74f68ba4-2185-414f-837c-9c813a6612de.png">

A partir, del campo número 1 que es el de la temperatura se derivaron las siguientes visualizaciones del dashboard que serán actualizadas a medida que se envia la información, como se ve en la siguiente imagen:
<img width="1185" alt="Captura de pantalla 2023-05-06 a la(s) 23 06 30" src="https://user-images.githubusercontent.com/65318375/236657187-ae5641c1-5a4b-459a-bed9-b18a8e20cf47.png">

Para la conexión a Thingspeak se tuvo que definir las siguientes variables en el código del maestro que es el que envia los datos a esta plataforma [4].
<img width="684" alt="Captura de pantalla 2023-05-06 a la(s) 23 07 26" src="https://user-images.githubusercontent.com/65318375/236657122-651bd9fd-efed-4523-bab7-dc139999e99b.png">

Se incluyó la librería ThingSpeak.h, se definión el ID y la API Key del canal para identificar a donde serán enviados los datos y unas instancia de WiFiCLiente para hacer peticiones HTTP y enviar los datos [4].

Por último, para poder enviar los datos al dashboard de ThingSpeak, se uso la función writeField de la librería ThingSpeak.h, donde se le envía el ID del canal, el número del campo para escribir los datos, la variable que contiene los datos y la API Key del canal, como se ve en la siguiente foto.
<img width="1038" alt="Captura de pantalla 2023-05-06 a la(s) 23 07 08" src="https://user-images.githubusercontent.com/65318375/236657241-81344fe3-d7a6-408c-a91d-f3c28b4c0a93.png">

