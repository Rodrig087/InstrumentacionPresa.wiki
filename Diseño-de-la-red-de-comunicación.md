# Introducción

La red de comunicación planteada para la recepción de datos de los diferentes dispositivos que conformaran la instrumentación de la Presa consta de dos partes: Una red de datos serial sobre bus RS485 que se encargará de comunicar los distintos sensores con el concentrador principal, y una red Ethernet que permitirá la comunicación de este con el sistema de monitoreo de la Presa mediante el protocolo Modbus TCP/IP.

# Comunicación serial

Para la comunicación serial se empezó por definir una arquitectura del tipo Maestro-Esclavo, donde el concentrador principal cumple el papel del dispositivo maestro y los distintos sensores cumplen el papel de los dispositivos esclavos. La arquitectura planteada tiene las siguientes características:
* La arquitectura admite un solo dispositivo maestro y hasta 254 esclavos.
* El dispositivo maestro es quien inicia la comunicación con los dispositivos esclavos mediante tramas de petición.
* El dispositivo maestro solo puede iniciar una trasacción Modbus a la vez.
* Las peticiones del maestro pueden ser del tipo unicast y broadcast.
* Las solicitudes del tipo unicast son recibidas por todos los dispositivos esclavos pero serán atendidas y/o respondidas únicamente por los dispositivos que hayan sido identificados por su código de dirección. Los códigos de dirección están en el rango de 1 a 254. 
* Las solicitudes del tipo broadcast son recibidas por todos los dispositivos esclavos, y serán atendidas por todos ellos pero ninguno responderá la solicitud. La dirección 0 esta reservada para las solicitudes de tipo broadcast.
* Bajo ninguna circunstancia los dispositivos esclavos iniciaran una comunicación con el dispositivo maestro o los demás esclavos.
* Solo los dispositivos esclavos tienen códigos de dirección. Al existir un solo dispositivo maestro en la red este no necesita de código de dirección para ser identificado.

## Formato de la trama de datos

Para el intercambio de mensajes de petición y respuesta entre los dispositivos de la red, fue necesario establecer un formato de entramado de datos. El formato escogido fue inspirado en el modelo utilizado por el protocolo MODBUS over Serial Line en modo ASCII (imagen), el cual esta explicado a detalle en la [web](http://www.modbus.org/docs/Modbus_over_serial_line_V1_02.pdf) oficial del protocolo; y consta de 4 elementos: El encabezado de la trama, los datos a intercambiar, un código de comprobación de errores y el delimitador de final de trama.

![Trama de datos Modbus ASCII](https://i.imgur.com/ssJlHLN.jpg)

El encabezado está compuesto por un único caracter “:” (3Ah) en tanto que el delimitador de final de trama está compuesto por el par caracter "Retorno de carro - Salto de línea" CRLF (0Dh + 0Ah). Los datos a intercambiar están almacenados en una trama [PDU](https://es.wikipedia.org/wiki/Unidad_de_datos_de_protocolo) de 4 bytes, la cual está compuesta por el código de dirección del dispositivo esclavo, el código de función y dos bytes de datos de carga útil. Finalmente la trama también dispone de un código de detección de errores de dos bytes, el cual es el encargado de verificar la integridad de los datos de la trama PDU. 

     | Encabezado |                        PDU                   |        CRC        |      Fin     |
     |   1 byte   |        2 bytes      |        n bytes         |      2 bytes      |    2 bytes   |
     |     :      | Dirección | Función | Data1 | Data2 | DataN  | CRC_MSB | CRC_LSB |  CR   |  LF  |
     |     0      |     1     |    2    |   3   |   4   |    n   |   n+3   |   n+4   |  n+5  |  n+6 |


## Algoritmo de detección de errores


## Diagrama de estado del dispositivo maestro

El comportamiento del dispositivo maestro se puede explicar mediante los siguientes estados:
* El estado **"Inactivo"** ocurre cuando no hay ninguna solicitud pendiente. Este es el estado inicial después del encendido. Una solicitud solo puede ser enviada en este estado. Después de enviar una solicitud, el maestro deja el estado **"Inactivo"** y no puede enviar una segunda solicitud al mismo tiempo.
* Cuando se envía una solicitud del tipo unicast a un esclavo, el maestro entra en el estado **"Esperando respuesta"** y se inicia un **"Tiempo de espera de respuesta"**. Esto impide que el maestro permanezca indefinidamente en el estado **"Esperando respuesta"**. El valor del **“Tiempo de espera de respuesta”** dependerá de la aplicación.
* Cuando se recibe una respuesta, el maestro la verificará antes de comenzar el procesamiento de datos. La verificación puede provocar algunos tipos de errores, como por ejemplo, una respuesta de un esclavo inesperado o un error en la trama recibida. En el caso de una respuesta recibida de un esclavo inesperado, el tiempo de espera de respuesta se seguirá ejecutando. En caso de que se detecte un error en la trama, se puede realizar un nuevo intento.
* Si no se recibe respuesta, el tiempo de espera de respuesta vence y se genera un error. Luego, el maestro pasa al estado **"Inactivo"**, lo que permite volver a intentar la solicitud. El número máximo de reintentos dependerá de la configuración que se haga en el dispositivo maestro.
* Cuando se envía una solicitud de tipo broadcast, los esclavos no responden; sin embargo, el maestro respeta una demora para permitir que cualquier esclavo procese la solicitud actual antes de enviar una nueva. Este retraso se llama **"Retraso de respuesta"**. Por lo tanto, el maestro tiene que esperar a que concluya este retraso antes de regresar al estado **"Inactivo"** y así poder enviar otra solicitud.
* En unicast, el **“Tiempo de respuesta”** debe establecerse lo suficiente como para que cualquier esclavo procese la solicitud y devuelva la respuesta; en broadcast, el **"Retraso de respuesta"** debe ser lo suficientemente larga para que cualquier esclavo procese solo la solicitud y pueda recibir una nueva. Por lo tanto, el **"Retraso de respuesta"** debería ser más corta que el **"Tiempo de espera de respuesta"**. Normalmente, el **"Tiempo de espera de respuesta"** es de 1 segundo a varios segundos a 9600 bps; y el **"Retraso de respuesta"** es de 100 ms a 200 ms.

## Diagrama de estado del dispositivo esclavo
El comportamiento de los dispositivos esclavos se puede explicar mediante los siguientes estados:
* El estado "Inactivo" ocurre cuando no hay ninguna solicitud pendiente. Este es el estado inicial después del encendido. 
* Cuando se recibe una solicitud, el esclavo verifica la trama antes de realizar la acción solicitada. Se pueden producir diferentes errores en esta etapa, como por ejemplo error de formato en la solicitud, acción no válida, etc.  En caso de error, se envía una respuesta al maestro con el código de error correspondiente.
* Una vez que se ha completado la acción requerida y la solicitud haya sido del tipo unicast, se forma un mensaje de respuesta  y se la envía al maestro. Si el esclavo detecta un error en la integridad de los datos de la trama de petición, no se devuelve ninguna respuesta al maestro.
