Objetivo del proyecto:
Este proyecto tuvo como objetivo desarrollar una implementación de un sistema computacional, basado en microcontroladores, para diseñar e implementar un reproductor de música con integración con un MBot, con el obejtivo de poder controlar los movimientos del mismo desde la misma interfaz del reproductor de música y que a su vez, sea posible cambiar la canción a reproducir a través de un teclado matricial. Estos sistemas son capaces de comunicarse de manera inalámbrica utilizando una base de datos (Firebase) a la cual se envian y reciben los datos correspondientes para la operación de ambos componenetes.
Material: RaspBerry Pi 4, MBot(Arduino 2560), ESP 32, teclado matricial y pantalla OLED.
![image](https://github.com/Ulishh/Diseno_de_sistemas_en_chip/assets/127231224/da5a87f8-6d80-44f4-96ec-742e29d4f754)
![image](https://github.com/Ulishh/Diseno_de_sistemas_en_chip/assets/127231224/0d2cf240-d941-480e-b8df-e682488a2aa4)
![image](https://github.com/Ulishh/Diseno_de_sistemas_en_chip/assets/127231224/055f1af2-a5a2-464e-ab41-f2d91eba7aff)
![image](https://github.com/Ulishh/Diseno_de_sistemas_en_chip/assets/127231224/0070642c-ebb8-4923-b883-fe8b345a9845)



## Interfaz Gráfica
La interfaz gráfica se desarrollo con ayuda de Qt Designer, una herrammienta para lenguaje python que facilita el desarrollo de interfaces gráficas, en esta se configuró la lista de canciones a desplegar, así como botones de "Play", "Pause", "Unpause" y "Stop", además de los botones requeridos para el control de Robot, ya sea instrucciones de adelante, atrás, izquierda y derecha.
![image](https://github.com/Ulishh/Diseno_de_sistemas_en_chip/assets/127231224/02c93d28-f067-4a00-97a6-7c97508c587a)

Dentro de la misma interfaz gráfica se realiaz toda la lógica requerida para la comunicación con la base de datos Firebase, utiliada para actualizar la posición del robot así como para obtener la canción a reproducir, la comunicación con el Display OLED I2C, utilizado para desplegar la información de la canción a reproducir (nombre de la canción, nombre del artista y nombre del álbum). Todo diseñado para correr en una RaspBerry 4 con sistema operativo Raspbian.

## Control Robot
Para el control del robot se trabajó directamente con los registros correspondientes para el control de cada uno de los motores y su movimiento deseado, así como la configuración UART y PWM.
### Código

        #define F_CPU 16000000UL
        #include <avr/io.h>
        #include <util/delay.h>
 
        //Código de movimiento de motores
        //Se declaran como salida los puertos G y B correspondientes a cada movimiento.
        void forward(){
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
        }

        //Se inicializa el UART con una configuración de 9600 bps
        void usart_init(void){
	UCSR2B =(1<<RXEN2)|(1<<TXEN2);   	//Enable receiver
	//UCSR2B =;                             //Enable transmitter
	UCSR2C =(1<<UCSZ21)|(1<<UCSZ20);	//8 bits
	
	//Desire bps = (clk/16(X+1))
	UBRR2L =103; //Valor de X para 9600 bps
        }

        //Código Main, recibe la instrucción de movimiento a través del puerto Serial
        int main(void){
        unsigned char ch;
	usart_init();
	
	//Definiciones robot
	DDRB = 0XFF; // PORTB output port
	DDRC = 0XFF; // PORTB output port
	DDRH = 0XFF; // PORTB output port
	DDRG = 0XFF; // PORTB output port
	
	TCCR1A = 0xA1;	//PB5 y PB4 Y WGMn1 y WGMn0 (01)
	TCCR1B = 0x0C;	//PH4 y PH5 y WGMn1 y WGMn0 (01)
	TCCR4A = 0x29; //WGMn3 y WGMn2 (01) Preescaler 1/255
	TCCR4B = 0x0C;	//WGMn3 y WGMn2 (01) Preescaler 1/255
	
	OCR1A = 128;  //Se determina el valor del PWM
	OCR1B = 128;  //Se determina el valor del PWM
	OCR4B = 128;  //Se determina el valor del PWM
	OCR4C = 128;  //Se determina el valor del PWM
	
	while (1)
	{
		
		while(!(UCSR2A&(1<<RXC2))); //Wait until new data
		ch = UDR2;
		
		if(ch == 'f'){
			//while (!(UCSR2A&(1<<UDRE2)));	//Data Register Empty Interrupt Enable
			forward();
			//T1Delay2sec();
		}
		else if(ch == 'b'){
			//while (!(UCSR2A&(1<<UDRE2)));	//Data Register Empty Interrupt Enable
			backward();
			//T1Delay2sec();
		}
		else if(ch == 'r'){
			//while (!(UCSR2A&(1<<UDRE2)));	//Data Register Empty Interrupt Enable
			right();
			//T1Delay2sec();
		}
		else if(ch == 'l'){
			//while (!(UCSR2A&(1<<UDRE2)));	//Data Register Empty Interrupt Enable
			left();
			//T1Delay2sec();
		}
		else if(ch == 's'){
			//while (!(UCSR2A&(1<<UDRE2)));	//Data Register Empty Interrupt Enable
			stop();
			//T1Delay2sec();
		}
	}
	return 0;
        }

## Adaptacion a FreeRTOS

## ESP 32