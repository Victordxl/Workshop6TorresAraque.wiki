Para esta sección se explicaran las partes del codigo que está dentro del Maestro y del esclavo:

### Código MAESTRO
<img width="674" alt="image" src="https://user-images.githubusercontent.com/71671375/236655722-c6f4e955-545b-4002-884d-d6461ae27499.png">

En esta primera parte del codigo del maestro se hacen todos los import necesarios para la conexion I2C, la de poder conectarse al WIFI y tambien el de La libreria de ThingSpeak.

Luego se definen el canal creado en thinkSpeak junto con la KEY para permitir la escritura o lectura en un canal privado.

En la linea 17 se espefica el tiempo maximo para que el ESP32 se pueda conectar a la internet que es 20 segundos, y se deben especificar los de la red WIFI y la clave wifi para que el conecte, todas estas variables seran necesrias mas adelante:

En la linea 24 se ejecuta el WiFi Client, para que ThingSpeak haga peticiones en el protocolo de comunicación HTTP.

en la 27 se especifica cual pin será la salida para cuando el sensor sobrepasa los 30 grados.

<img width="687" alt="image" src="https://user-images.githubusercontent.com/71671375/236655991-e435b514-5c26-4e71-93d8-b0dea5480eca.png">
En la Imagen anterior se crea la función "connecto to Wifi()"

<img width="475" alt="image" src="https://user-images.githubusercontent.com/71671375/236656059-86459f25-1e74-4c35-a0c6-d6c96b103b0c.png">

En el setup se inicializan los pines GPI021 y el GPI22, como los SDA Y SCL respectivamente, esto forma parte de la conexión I2C , luego se colocó que el la varible led trigger sea como output. Luego se colocó cual será la frecuencia de la comunicación serial, se ejecuta la funcion connect to wifi y por ultimo se inicializa la conexion con ThingSpeak

<img width="683" alt="image" src="https://user-images.githubusercontent.com/71671375/236656180-4037287b-cec8-4527-a561-ed1ff4edef99.png">
<img width="919" alt="image" src="https://user-images.githubusercontent.com/71671375/236656192-1bc6c22b-b1f8-4591-aa5e-31f35498935b.png">

Lo primero que se muestra en el codigo del loop es la conexción I2C, con sus respectivos comentarios. 

Se reciben los datos del esclavo, y este los muestra en el terminal, y a su vez compara si su temperatura es mayor a 30 grados, activa al led y si es menor, lo deja apagaod.

En la linea 109, se envian todos los datos que ThingSpeak necesita para poder mostrarlos

Por ultimo se coloca un delay de 3 segundos, que es lo que se demora en recibir los datos del esclavo.

### Codigo ESCLAVO

<img width="632" alt="image" src="https://user-images.githubusercontent.com/71671375/236656494-ee46cab2-3294-4af2-bad7-97089782fc41.png">
En la imagen anteior se inicializan las variables que donde estarán el sensor, la variables del valor de la temperatura, el voltaje, la de conversión, y un string que que cambia los celsius a un tipo string 

<img width="914" alt="image" src="https://user-images.githubusercontent.com/71671375/236656548-fc89fa4b-b934-4fc3-a917-ed16f082d88b.png">

En el setup, se coloca el pin del senor como entrada, y se inicia la conexion I2C con el ESP32, que hará de rol de maestro.

<img width="913" alt="image" src="https://user-images.githubusercontent.com/71671375/236656581-988da860-01f8-4532-8af2-e501370cf46d.png">

Aqui se hace la lectura del pin del sensor de temperatura,y se hace la conversión de ese dato, ya que este lo recibe en milivoltios y toca pasarlo a un dato que float para que el maestro lo pueda recibir.

Y se le coloca un delay de 3 segundos al igual que al maestro.
<img width="915" alt="image" src="https://user-images.githubusercontent.com/71671375/236656849-2f1dd3c1-645d-43b2-9331-8b5c607a8d44.png">

Por ultimo esta parte del codigo se encarga de enviar los datos al maestro cuando el mismo los solicita, y los envia Byte a Byte. 
