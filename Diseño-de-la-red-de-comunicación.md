# Introducción

La red de comunicación planteada para la recepción de datos de los diferentes dispositivos que conformaran la instrumentación de la Presa consta de dos partes: Una red de datos serial sobre bus RS485 que se encargará de comunicar los distintos sensores con el concentrador principal, y una red Ethernet que permitirá la comunicación de este con el sistema de monitoreo de la Presa mediante el protocolo Modbus TCP/IP.

# Comunicación serial

Para la comunicación serial se empezó por definir una arquitectura del tipo Maestro-Esclavo, donde el concentrador principal cumple el papel del dispositivo maestro y los distintos sensores cumplen el papel de los dispositivos esclavos. La arquitectura planteada tiene las siguientes características:
* La arquitectura admite un solo dispositivo maestro y hasta 254 esclavos.
* El dispositivo maestro es quien inicia la comunicación con los dispositivos esclavos mediante tramas de petición.
* El dispositivo maestro solo puede iniciar una trasacción Modbus a la vez.
* Las peticiones del maestro pueden ser del tipo unicast y broadcast.
* Las solicitudes del tipo unicast son recibidas por todos los dispositivos esclavos pero serán atendidas y/o respondidas únicamente por los dispositivos que hayan sido identificados por su código de dirección. Los códigos de dirección están en el rango de 1 a 254. 
* Las solicitudes del tipo broadcast son recibidas por todos los dispositivos esclavos, y serán atendidas por todos ellos pero ninguno responderá la solicitud.La dirección 0 esta reservada para las solicitudes de tipo broadcast.
* Bajo ninguna circunstancia los dispositivos esclavos iniciaran una comunicación con el dispositivo maestro o los demás esclavos.

## Formato de la trama de datos

Para el intercambio de mensajes de petición y respuesta entre los dispositivos de la red, fue necesario establecer un formato de entramado de datos. El formato escogido fue inspirado en el modelo utilizado por el protocolo MODBUS over Serial Line en su variacion ASCII (imagen), el cual esta explicado a detalle en la [web](http://www.modbus.org/docs/Modbus_over_serial_line_V1_02.pdf) oficial del protocolo; y consta de 4 elementos: El encabezado de la trama, los datos a intercambiar, un código de comprobación de errores y el delimitador de final de trama.

![Trama de datos Modbus ASCII](https://i.imgur.com/ssJlHLN.jpg)

El encabezado está compuesto por un único caracter “:” (3Ah) en tanto que el delimitador de final de trama está compuesto por el par caracter de retorno de línea CRLF (0Dh + 0Ah). Los datos a intercambiar están almacenados en una trama [PDU](https://es.wikipedia.org/wiki/Unidad_de_datos_de_protocolo) de 4 bytes, la cual está compuesta por el código de dirección del dispositivo esclavo, el código de función y dos bytes de datos de carga útil. Finalmente la trama también dispone de un código de detección de errores de dos bytes, el cual es el encargado de verificar la integridad de los datos de la trama PDU. 

     | Encabezado |                    PDU              |        CRC        |      Fin     |
     |   1 byte   |                  4 bytes            |      2 bytes      |    2 bytes   |
     |     :      | Dirección | Función | Data1 | Data2 | CRC_MSB | CRC_LSB |  CR   |  LF  |


