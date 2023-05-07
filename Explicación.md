Para este proyecto se realizó una primera parte de investigación sobre los controladores I2C: 
Un controlador I2C:

Se trata de una comunicación síncrona es decir, el maestro comunicará los datos al esclavo 1 y este leerá los datos hasta que el maestro deje de enviar datos. Así sería la comunicación síncrona de forma muy resumida.[1]

Ya teniendo claro lo que es un controlador I2C se empezó a investigar sobre como realizar una conexión I2C por tinkercad para probar las conexiones antes de iniciar con el cableado fisico. 

Se utilizó un proyecto llamado "Simple Wire.h Communications"[2] publicado en Tinkercad como primera guía.

<img width="882" alt="image" src="https://user-images.githubusercontent.com/71671375/236654210-58c0e064-27be-4d63-9936-ea230cf1700b.png">

Luego, se realizó un diagrama, el cual incluye todas las especificaciones que requiere el WorkShop.
![image](https://user-images.githubusercontent.com/71671375/236657056-39c3cb07-17f1-42b4-ab15-1bb4b15c18d7.png)


A partir de esto, se creo un proyecto en tinekercad con un LM35 y un con Dos arduino UNO, uno que fuera el esclavo y el otro el master. En al siguiente imagen se logra apreciar esto.
<img width="382" alt="image" src="https://user-images.githubusercontent.com/71671375/236654310-d3914a2a-91cc-4bc1-ad8d-38a1eae1aae1.png">

Luego de esto, se investigó sobre las caratesiticas del LM35 y como sensor de temperatura de manera analogica. Se encontró una pagina donde explican como funciona dicho sensor y lo relaciona con la conexión I2C, luego se modificó el codigo para que encajara en los requisitos del proyecto

Dicho proyecto se encontró en Tinkercad llamado, "temperature LM35 sensor with Arduino" [3]. A continuación una previsualizacion de como se ve el proyecto:
<img width="596" alt="image" src="https://user-images.githubusercontent.com/71671375/236654610-a1266aa7-e4f8-43fc-8748-caf402009d6b.png">

Luuego de hacer que funionara se pasó a hacer la interacción Persona-Maquina, y es el "como el usuario ve los datos" y para ello se hace en ThingSpeak el cual es una plataforma de MathWorks. Esta parte se explicará detalladamente en la siguiente sección con todos los cambios que se realizaron:

