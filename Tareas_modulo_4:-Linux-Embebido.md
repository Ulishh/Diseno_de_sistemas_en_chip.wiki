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

Conclusión:
 
Podemos concluir que los protocolos de comunicación como lo puede ser UART son de gran ayuda para establecer comunicación con una variedad de dispositivos, que pueden incluso no compartir el mismo voltaje entre sus pines de comunicación o que difieran en la lógica del controlador, siendo de gran utilidad en este caso para poder comunicar un Arduino Mega y una RaspBerry y enviar 7 mensajes a través de una comunicación serial entre ambos.
Podemos extrapolar este tipo de usos para infinidad de dispositivos, que como mencionamos anteriormente, no requieren de ni siquiera compartir la misma arquitectura para establecer comunicación y de esta manera aprovechar las ventajas que cada arquitectura o estándar posee dependiendo de la aplicación para la que se requiera.


# 2.- Raspberry y I2C

Introducción

Continuando con la actividad de comunicación mediante UART, en esta actividad se trabajara con el protocolo de comunicación I2C con el objetivo de desplegar texto en una pantalla OLED de 128x64, para esto se requiere trabajar de manera síncrona con ambos protocolos de comunicación ya que se requiere de la comunicación del Arduino con la RaspBerry y la comunicación de la RaspBerry con la pantalla OLED.
El objetivo de esta actividad es desplegar en la pantalla el nombre de los integrantes del equipo, así como tras un pequeño delay, recibir mensajes de la Arduino mediante la comunicación UART y también ser desplegados en la pantalla.

Desarrollo

Como se mencionó anteriormente, para realizar esta práctica, fue necesario realizar prácticas para aprender a utilizar una RaspBerry Pi, un Arduino Mega y se utilizaron los siguientes periféricos para las conexiones correspondientes. 

![image](https://user-images.githubusercontent.com/105245957/234027545-29881763-c959-4e6b-884b-b7853cb96e2f.png)


El monitor, teclado y mouse, los ocupamos para poder ver el sistema de la Raspberry Pi, en la cual, después de entrar, podemos cargar y correr archivos por medio de la memoria micro SD.
En el caso para esta actividad utilizamos el protocolo de comunicación I2C, la tarjeta arduino mega y una pantalla oled, para enviar mensajes por medio de la pantalla oled.

![image](https://user-images.githubusercontent.com/105245957/234027675-9dccdc28-d60b-49aa-b4e0-cc4ba50ca2ea.png)

Primero conectamos la raspberry a la pantalla oled. En las siguientes imágenes se muestran los propósitos de cada pin.
Como se puede visualizar en las imágenes, se muestran los Pinout de la pantalla y de la raspberry. De acuerdo a eso conectamos la pantalla a voltaje de 3.3 volts en el pin 1, el GND lo conectamos al pin 6, el SCL (Serial Clock) al pin GPIO3 y el SDA (Serial Data) al pin GPIO2, estos últimos 2 tienen su pin reservado con ese mismo propósito y se señala en el pinout de la raspberry. Una vez conectado la pantalla oled, hicimos pruebas para mandar datos a la pantalla desde un código escrito en python y ya teniendo eso, conectamos la arduino mega con un código previamente cargado hecho arduino, para que mande datos por el puerto UART a la raspberry y nosotros podamos mandar los datos recibidos a la pantalla oled, para hacer esto posible creamos varias imágenes en el código en python para que no se sobreescriba el texto. 


Código Arduino:

![image](https://user-images.githubusercontent.com/105245957/234027773-44dbdf5d-a858-4e74-8612-65642000cdc7.png)

Antes de correr el codigo de python se debe verificar que la pantalla oled este siendo detectada por la raspberry, por lo que se corre el siguiente codigo en terminal

<img width="380" alt="image" src="https://github.com/Ulishh/Diseno_de_sistemas_en_chip/assets/105245957/e1d79308-1b5f-4bc3-9e28-d02265e57688">

Después de verificar que haya sido detectado el dispositivo, se debe obtener la direccion generada por la conexión para ponerla en el codigo y que pueda correr, esta linea se cambia donde se define el serial y su velocidad, esta es la linea de codigo que se debe correr en terminal 

<img width="411" alt="image" src="https://github.com/Ulishh/Diseno_de_sistemas_en_chip/assets/105245957/884f71cb-03ee-4b37-9ae9-2fed6e68c15b">

Luego de obtener los datos necesarios para dibujar en la pantalla oled. El código de python se utiliza para establecer la comunicación serial entre el Arduino y la RaspBerry Pi, primero establece la velocidad de transmisión de datos o baudios a los cuales se comunican ambos dispositivos en la función setup() como se requiere en el protocolo UART para finalmente mandar los 7 mensajes arbitrarios en la función loop utilizando Serial.println(“”) y un delay de 3 segundos una vez enviados los 7 mensajes.

Código Python:

![image](https://user-images.githubusercontent.com/105245957/234027955-83b5452d-12e8-4d45-ac41-02b6454ab16b.png)

Este código en python establece el protocolo de comunicación I2C y asigna los pines de SCL y SDA y también lee datos del puerto serial que envía la tarjeta arduino mega, después básicamente lo que hace es crear imágenes en negro, sobre las cuales dibuja el texto ingresado en blanco y en las mismas funciones se definen los parametros de las coordenadas, para poner el texto más a la izquierda, derecha, arriba o abajo y para borrar texto, lo que hace es mejor crear otra imagen y despues de crear una nueva pantalla en negro, manda a llamar la nueva imagen creada con los nuevos dibujos. 
Resultados
Con el código que se realizó y las conexiones debidamente hechas obtuvimos el resultado esperado. Al correr el código se muestra primero una pantalla donde se puede visualizar los nombres de los integrantes del equipo y al cabo de 3 segundos, la pantalla se pone en negro y cambia a otra imagen en la cual se muestran las 7 lectura del puerto serial con su debido espacio entre linea y linea de texto.
Video de funcionamiento:

![image](https://user-images.githubusercontent.com/105245957/234028045-93fd6e0c-9682-4b81-be9e-b70a7e4e1ab6.png)

[Link](https://drive.google.com/file/d/1fPc1Mmo8Fmq79FMIdZ1kJSEhBWlE772h/view?usp=share_link)




Conclusión:

Esta actividad nos ayudó a implementar diversos protocolos de comunicación entre diversos dispositivos y periféricos, como lo son el Arduino, la RaspBerry y la pantalla OLED para poder desplegar en la pantalla los mensajes requeridos, en nuestro caso los nombres de los integrantes del equipo, así como los 7 mensajes transmitidos por el Arduino a la RaspBerry, utilizando el mismo proceso descrito en la actividad anterior aunado a la comunicación por I2C con el display. Para esto se utilizaron los puertos designados en la RaspBerry designados para este tipo de comunicaciones, así como requirió de la soldadura de los pines en el display para su funcionamiento. Al final fue una actividad muy completa que involucra aplicar los conocimientos adquiridos en este bloque y los anteriores de la carrera en cuanto a escritura de código y protocolos de comunicación entre dispositivos.

# 3.- PyQt y el diseño de interfaz gráfica
Introducción

En esta actividad se trabajó con Qt Design para la elaboración de una interfaz gráfica que se integrara con un programa de Phyton capaz de leer tres entradas del usuario (nombre del archivo, texto y líneas de texto), siendo capaz de mostrar la cantidad de vocales y consonantes, y posteriormente escribir el texto en un archivo .txt espcíficado.

Instalación de paquetería: [Link](https://github.com/Ulishh/Diseno_de_sistemas_en_chip/wiki/Instalación-de-paquetería)

Desarrollo

Se empezó con el diseño de la interfaz con el uso de [Qt Designer](https://build-system.fman.io/qt-designer-download) con tal de facilitar el diseño e implementación de las líneas de texto, push button y etiquetas, como se muestra a continuación:

<img width="960" alt="image" src="https://github.com/Ulishh/Diseno_de_sistemas_en_chip/assets/105245957/d32da228-a24a-4957-a0c8-6c8fefa9d582">

Luego convertimos el archivo ui que genero Qt Designer a un archivo de python con el comando "pyuic5 -x nombre_archivo.ui -o nombre_archivo.py" 

Como resultado final obtenemos la siguiente interfaz corriendolo como un codigo en python:

![image](https://user-images.githubusercontent.com/127231224/234738131-cfbd98d4-2e84-455a-b152-39dc144762a0.png)

Una vez teniendo el archivo con extensión .ui se utilizó el comando 
**pyuic.exe -x [Nombre_archivo].ui -o [Nombre_archivo].py** 
para hacer la conversión a un archivo python y así poder ser importado a nuestro programa.
Ejemplo del código de interfaz gráfica en Python:

![image](https://user-images.githubusercontent.com/127231224/234739574-de63a514-cfc7-48d9-b243-a44ba911d944.png)
![image](https://user-images.githubusercontent.com/127231224/234739664-4dcef7d7-0d31-4e4d-b3bf-8c9435297f8b.png)

Posteriormente se declaró la función **.analizar()** la cual va a ser la encargada de leer los valores dentro de los editores de línea y de texto, crear el archivo .txt, realizar la cuenta de vocales y consonantes, así como de escribir dentro del archivo creado.
El código implementado se muestra a continuación:

![image](https://user-images.githubusercontent.com/127231224/234747138-c20e20ae-98eb-466b-973d-c26cab71a875.png)


Por último el código que configura y muestra la Interfaz Gráfica para ser desplegada por la ventana creada.

![image](https://user-images.githubusercontent.com/127231224/234742085-01ec9bb4-9ac8-4059-84b0-cbe8a4c9d9c3.png)

Resultado:

![image](https://user-images.githubusercontent.com/127231224/234747017-5e7dc996-18c3-41a0-a7eb-c9a1892fb19d.png)

![image](https://user-images.githubusercontent.com/127231224/234742461-46e73774-ea29-47eb-bcd1-a456553cff4e.png)
![image](https://user-images.githubusercontent.com/127231224/234742521-68b24f95-e4bc-4fff-85db-1bf29aae9f95.png)

Link de descarga:
[Archivo python](https://github.com/Ulishh/Diseno_de_sistemas_en_chip/blob/main/interfaz_grafica_1.py)

Conclusión:

Herramientas como Qt Designer y el uso de lenguajes de programación de alto nivel como Python, facilitan en gran medida la realización de un programa con una interfaz gráfica más intuitiva para el usuario, en lugar de ingresar datos por la terminal, sino más bien en una ventana emergente que indica de mejor manera que es lo que es espera del usuario, permitiendo incluso arrogar directamente el resultado de dicho programa.
Sin duda las interfaces gráficas han ayudado al área de computación a volverse más mainstream y que alcance la mayor cantidad de usuarios posibles, desde niños pequeños hasta adultos mayores, ya que vuelve la interacción mucho más lógica y accesible, imagina tener que controlar todo por consolo como en las primeras décadas de computación del siglo pasado, sin duda desincentivaría a millones de personas a utilizar este tipo de tecnologías computacionales y se dejarían para uso de usuarios más experimentados en el tema. De ahí la importancia de sistemas operativos como Windows y MacOS con sus interfaces gráficas mucho más intuitivas y lógicas.

# 4.- PyGame

Introducción:
En esta actividad se realizó un programa en python que despliega una animación de 800x800, donde dos objetos se desplazan horizontal y verticalmente, en este se emplean dos efectos sonoros; 
Esta actividad nos enseña a generar interfases interactiva, como lo es un videojuego con el uso de python y una raspberry pi, que es con lo que hemos estado trabajando.

Instalación de paquetería: [Link](https://github.com/Ulishh/Diseno_de_sistemas_en_chip/wiki/Instalación-de-paquetería)

Desarollo: 
Dado que el mini videojuego deberá de correr dentro de las RaspBerry Pi, se ocupan las siguientes herramientas: monitor, ratón, teclado, memoria micro, RaspBerry Pi con su cargador.
![image](https://github.com/Ulishh/Diseno_de_sistemas_en_chip/assets/93226162/7941170b-ba39-4aeb-b9aa-1efb13c851bf)
De igual manera, de sarrollamos un código en python, donde agregamos la librería adecuada de pygame para el código y exportamos los archivos de sonidos correspondientes. 
- Código py: 
![image](https://github.com/Ulishh/Diseno_de_sistemas_en_chip/assets/93226162/0cf51f9c-d8ad-4465-a76f-795e4c2f7ad7)
![image](https://github.com/Ulishh/Diseno_de_sistemas_en_chip/assets/93226162/a489c772-0de8-4d1e-8df8-d245240350c5)
![image](https://github.com/Ulishh/Diseno_de_sistemas_en_chip/assets/93226162/034d45c0-8d0f-411e-a2bf-224308bbed6d)
![image](https://github.com/Ulishh/Diseno_de_sistemas_en_chip/assets/93226162/7afc2324-ad93-4317-87e2-aede376b94a6)
![image](https://github.com/Ulishh/Diseno_de_sistemas_en_chip/assets/93226162/027e92b3-bf22-44e0-b027-3d65c071a920)

Resultados: 

Como resultados, tenemos un videojuego iteractivo, con un fondo estético y una animación que se va moviendo por la pantalla, como vemos en la siguiente imagen.
![image](https://github.com/Ulishh/Diseno_de_sistemas_en_chip/assets/93226162/d81bccf6-ee5d-4247-897e-93f5edb5fd2c)

Video: 
https://drive.google.com/file/d/1ltpHrLk2gHZUgMLawQ1tcnHq7vxEbEpw/view?usp=sharing

Una copia de este videojuego puede ser descargado utilizando el siguiente link: [Juego](https://github.com/Ulishh/Diseno_de_sistemas_en_chip/blob/main/Juego_PacificRim.zip)

Conclusión: 

En esta actividad aprendimos a generar una interfáz interactiva con sonido por medio del desarrollo de un videojuego utilizando un código realizado con Python, de tal manera que corra de manera correcta al momento de pasarlo a la RaspBerry.