# 1.- Raspberry y UART

Raspberry y UART

Introducción
Para esta actividad se nos pide establecer una comunicación UART entre una RaspBerry y un Arduino a través de uno de los puertos USB de la RaspBerry con el objetivo que el arduino sea capaz de enviar 7 mensajes a través del protocolo de comunicación UART que deben ser recibidos y desplegados en la terminal de la RaspBerry .

Desarrollo

Como se mencionó anteriormente, para realizar esta práctica, fue necesario realizar prácticas para aprender a utilizar una RaspBerry Pi, un Arduino Mega y se utilizaron los siguientes periféricos para las conexiones correspondientes. 

![image](https://user-images.githubusercontent.com/105245957/234018130-0cda0503-b83c-4dfc-8214-7356d0e0d6f3.png)


El monitor, teclado y mouse, los ocupamos para poder ver el sistema de la Raspberry Pi, en la cual, después de entrar, podemos cargar y correr archivos por medio de la memoria micro SD.
En el caso para esta actividad la conexión entre el Arduino y las RaspBerry se realiza mediante conexión USB(COM) esto con tal de evitar problemas de compatibilidad entre ambos sistemas embebidos, esto debido a la diferencia de voltajes que cada una de estas placas usa para sus puertos GPIO.
Se utiliza también una tarjeta Arduino Mega para mandar datos por el serial con un código que se realiza en arduino, para que al conectarlo a la raspberry por medio del puerto USB, este pueda leer e imprimir los datos que recibe por el puerto UART con un código que se realiza en python.
![image](https://user-images.githubusercontent.com/105245957/234018273-648fff06-8978-44c0-ac13-e2c7706f4d4d.png)


Código Arduino:
![image](https://user-images.githubusercontent.com/105245957/234018411-50add5d1-9fc3-4fbb-8a4d-5c2c6a073794.png)

Este código se utiliza para establecer la comunicación serial entre el Arduino y la RaspBerry Pi 4, primero establece la velocidad de transmisión de datos o baudios a los cuales se comunican ambos dispositivos en la función setup() como se requiere en el protocolo UART para finalmente mandar los 7 mensajes arbitrarios en la función loop utilizando Serial.println(“”) y un delay de 3 segundos una vez enviados los 7 mensajes.
Comandos:
Se utiliza el comando ls -l /dev/tty* para obtener la ruta de comunicación entre ambos dispositivos.

Código python:
![image](https://user-images.githubusercontent.com/105245957/234018506-4f1c5114-3a70-4aeb-adf1-ef79cfcd64a5.png)

Este código en python se utiliza para desplegar en la terminal los mensajes enviados por el Arduino a través de comunicación serial, para esto se importa la librería Serial con el fin de utilizar estas funciones. Primero se declara el puerto serial con su ruta de acceso y los baudios de comunicación, es importante recalcar que la velocidad de transmisión debe ser la misma en ambos códigos para que la comunicación sea exitosa. Posteriormente se realiza un ciclo for con la función readline()  para desplegar python de manera correcta todos los mensajes.

Resultados
![image](https://user-images.githubusercontent.com/105245957/234018710-de60d7f4-c6b5-476b-8d5c-28d6608274ec.png)

Conclusión 
Podemos concluir que los protocolos de comunicación como lo puede ser UART son de gran ayuda para establecer comunicación con una variedad de dispositivos, que pueden incluso no compartir el mismo voltaje entre sus pines de comunicación o que difieran en la lógica del controlador, siendo de gran utilidad en este caso para poder comunicar un Arduino Mega y una RaspBerry y enviar 7 mensajes a través de una comunicación serial entre ambos.
Podemos extrapolar este tipo de usos para infinidad de dispositivos, que como mencionamos anteriormente, no requieren de ni siquiera compartir la misma arquitectura para establecer comunicación y de esta manera aprovechar las ventajas que cada arquitectura o estándar posee dependiendo de la aplicación para la que se requiera.


# 2.- Raspberry y I2C
Reporte