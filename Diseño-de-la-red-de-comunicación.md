# Introducción

La red de comunicación planteado para la recepción de datos de los diferentes dispositivos que conformaran la instrumentación de la Presa consta de 2 partes: Una red de datos serial sobre bus RS485 que se encargará de comunicar los distintos sensores con el concentrador principal,
***
 y una red Ethernet que permitirá la comunicación de este con el sistema de monitoreo de la Presa mediante el protocolo Modbus TCP/IP.

# Comunicación serial

Para la comunicación serial se empezó por definir una arquitectura del tipo Maestro-Esclavo, donde el concentrador principal cumple el papel del dispositivo maestro y los distintos sensores cumplen el papel de los dispositivos esclavos. La arquitectura planteada tiene las siguientes características:
* El dispositivo maestro es quien inicia la comunicación con los dispositivos esclavos mediante tramas de petición.
* Las peticiones del maestro pueden ser del tipo unicast y broadcast.
* Las solicitudes del tipo unicast son recibidas por todos los dispositivos esclavos pero serán atendidas y respondidas únicamente por los dispositivos que hayan sido identificados por su código de dirección.
* Las solicitudes del tipo broadcast son recibidas por todos los dispositivos esclavos, y serán atendidas por todos ellos pero ninguno responderá la solicitud.
* Bajo ninguna circunstancia los dispositivos esclavos iniciaran una comunicación con el dispositivo maestro o los demás esclavos.




