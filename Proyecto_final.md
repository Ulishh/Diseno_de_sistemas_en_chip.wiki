Objetivo del proyecto:
Este proyecto tuvo como objetivo desarrollar una implementación de un sistema computacional, basado en microcontroladores, para diseñar e implementar un reproductor de música con integración con un MBot, con el obejtivo de poder controlar los movimientos del mismo desde la misma interfaz del reproductor de música y que a su vez, sea posible cambiar la canción a reproducir a través de un teclado matricial. Estos sistemas son capaces de comunicarse de manera inalámbrica utilizando una base de datos (Firebase) a la cual se envian y reciben los datos correspondientes para la operación de ambos componenetes.
Material: RaspBerry Pi 4, MBot(Arduino 2560), ESP 32, teclado matricial y pantalla OLED.

## Interfaz Gráfica
La interfaz gráfica se desarrollo con ayuda de Qt Designer, una herrammienta para lenguaje python que facilita el desarrollo de interfaces gráficas, en esta se configuró la lista de canciones a desplegar, así como botones de "Play", "Pause", "Unpause" y "Stop", además de los botones requeridos para el control de Robot, ya sea instrucciones de adelante, atrás, izquierda y derecha.
![image](https://github.com/Ulishh/Diseno_de_sistemas_en_chip/assets/127231224/02c93d28-f067-4a00-97a6-7c97508c587a)

Dentro de la misma interfaz gráfica se realiaz toda la lógica requerida para la comunicación con la base de datos Firebase, utiliada para actualizar la posición del robot así como para obtener la canción a reproducir, la comunicación con el Display OLED I2C, utilizado para desplegar la información de la canción a reproducir (nombre de la canción, nombre del artista y nombre del álbum). Todo diseñado para correr en una RaspBerry 4 con sistema operativo Raspbian.

## Control Robot
Para el control del robot se trabajó directamente con los registros correspondientes para el control de cada uno de los motores y su movimiento deseado, así como la configuración UART y PWM.
### Definición de funciones
`void forward(){
	PORTC  =  0b00010101; // Input1 e Input2 de M1, M2 y M4
	PORTG  =  0b00000001; // Input1 e Input2 de M3
}

void backward(){
	PORTC  =  0b00101010; // Input1 e Input2 de M1, M2 y M4
	PORTG  =  0b00000010; // Input1 e Input2 de M3
}

void right(){
	PORTC  =  0b00101001; // Input1 e Input2 de M1, M2 y M4
	PORTG  =  0b00000001; // Input1 e Input2 de M3
}

void left(){
	PORTC  =  0b00010110; // Input1 e Input2 de M1, M2 y M4
	PORTG  =  0b00000010; // Input1 e Input2 de M3
}

void stop(){
	PORTC  =  0b00000000; // Input1 e Input2 de M1, M2 y M4
	PORTG  =  0b00000000; // Input1 e Input2 de M3
}`

## ESP 32