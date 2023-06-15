Objetivo del proyecto

Este proyecto tuvo como objetivo desarrollar una implementación de un sistema computacional, basado en microcontroladores, para diseñar e implementar un reproductor de música con integración con un MBot, con el obejtivo de poder controlar los movimientos del mismo desde la misma interfaz del reproductor de música y que a su vez, sea posible cambiar la canción a reproducir a través de un teclado matricial. Estos sistemas son capaces de comunicarse de manera inalámbrica utilizando una base de datos (Firebase) a la cual se envian y reciben los datos correspondientes para la operación de ambos componenetes.
Material: RaspBerry Pi 4, MBot(Arduino 2560), ESP 32, teclado matricial y pantalla OLED.
![image](https://github.com/Ulishh/Diseno_de_sistemas_en_chip/assets/127231224/0d2cf240-d941-480e-b8df-e682488a2aa4)

## Detalles de la conexión

![image](https://github.com/Ulishh/Diseno_de_sistemas_en_chip/assets/127231224/2c71b4dc-0a94-4a39-b285-71d3eebb1460)

## Interfaz Gráfica
La interfaz gráfica se desarrollo con ayuda de Qt Designer, una herramienta que almacena la interfaz como un archivo ".ui" y que es posible convertir ese archivo a lenguaje python para facilitar el desarrollo de interfaces gráficas, en esta se configuró la lista de canciones a desplegar, así como botones de "Play", "Pause", "Unpause" y "Stop", además de los botones requeridos para el control de Robot, ya sea instrucciones de adelante, atrás, izquierda y derecha.

![image](https://github.com/Ulishh/Diseno_de_sistemas_en_chip/assets/127231224/02c93d28-f067-4a00-97a6-7c97508c587a)

Dentro de la misma interfaz gráfica se realiza toda la lógica requerida para la comunicación con la base de datos Firebase, utilizada para actualizar la posición del robot así como para obtener la canción a reproducir automaticamente cuando el dato en la Firebase cambie, además la comunicación con el Display OLED por medio del protocolo de comunicación I2C, fue utilizado para desplegar la información de la canción a reproducir (nombre de la canción, nombre del artista y nombre del álbum). Todo diseñado para correr en una RaspBerry 4 con sistema operativo Raspbian.

### Código
> Insertar codigo

## Base de datos (firebase)
Para la base de datos creamos una sección/nodo llamado "mbot" dentro de la cual hay otros 3 nodos, uno esta destinado para el número de la canción a reproducir, otro para la dirección del mbot y el último para los sensores del mbot, saber cual esta siendo detectado, el de colisión o el de proximidad. Por medio de la base de datos comunicamos los microcontroladores para que lean los valores de los nodos y para que actualicen los valores de acuerdo a la programación

<img width="680" alt="image" src="https://github.com/Ulishh/Diseno_de_sistemas_en_chip/assets/105245957/6f7acc23-d429-4e05-85a5-a3a527b0489e">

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
	UBRR2L =103;                            //Valor de X para 9600 bps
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
	
	TCCR1A = 0xA1;  //PB5 y PB4 Y WGMn1 y WGMn0 (01)
	TCCR1B = 0x0C;	//PH4 y PH5 y WGMn1 y WGMn0 (01)
	TCCR4A = 0x29;  //WGMn3 y WGMn2 (01) Preescaler 1/255
	TCCR4B = 0x0C;	//WGMn3 y WGMn2 (01) Preescaler 1/255
	
	OCR1A = 128;  //Se determina el valor del PWM
	OCR1B = 128;  //Se determina el valor del PWM
	OCR4B = 128;  //Se determina el valor del PWM
	OCR4C = 128;  //Se determina el valor del PWM
	
	while (1)
	{
		while(!(UCSR2A&(1<<RXC2))); //Esperar a nueva información
		ch = UDR2;
		
		if(ch == 'f'){
			forward();
		}
		else if(ch == 'b'){
			backward();
		}
		else if(ch == 'r'){
			right();
		}
		else if(ch == 'l'){
			left();
		}
		else if(ch == 's'){
			stop();
		}
	}
	return 0;
        }

## Adaptacion a FreeRTOS
El mismo código realizado en MiroChip se pasó a FreeRTOS, el cual es un sistema operativo de tiempo real para dispositivos embebidos, este sistema operativo fue utilizado para la implementación de las tareas de los sensores de colisión, estos datos son enviados y recibidos a través de una Queue, este dato es recibido posteriormente por el ESP-32 para ser subido a la base de datos y luego ser analizado por el reproductor MP3.
### Código

    #include <Arduino.h>
    #include <Wire.h>
    #include <SoftwareSerial.h>
    #include "src/MeSingleLineFollower.h"
    #include "src/MeCollisionSensor.h"
    #include "src/MeBarrierSensor.h"
    #include "src/MeNewRGBLed.h"
    #include <MeMegaPi.h>
    #include <avr/io.h>
    #include <Arduino_FreeRTOS.h>
    #include "semphr.h"
    #include "queue.h"

    #define F_CPU 16000000
    #define USART_BAUDRATE 9600
    #define UBRR_VALUE (((F_CPU / (USART_BAUDRATE * 16UL))) - 1)
 
    QueueHandle_t myQueue;
    TaskHandle_t vMotoresHandle;

    //buffer para el UART
    unsigned char mybuffer[25];
    unsigned int mybuffer_int[25];
    unsigned char ch;
    bool motor_flag_stop= false;

    MeBarrierSensor barrier_60(60);
    MeBarrierSensor barrier_61(61);
    MeBarrierSensor barrier_62(62);
    MeCollisionSensor collision_65(65);
    MeCollisionSensor collision_66(66);
    MeNewRGBLed rgbled_67(67,4);
    MeNewRGBLed rgbled_68(68,4);

    MeMegaPiDCMotor motor_1(1);
    MeMegaPiDCMotor motor_9(9);
    MeMegaPiDCMotor motor_2(2);
    MeMegaPiDCMotor motor_10(10);
    MeMegaPiDCMotor motor_3(3);
    MeMegaPiDCMotor motor_11(11);
    MeMegaPiDCMotor motor_4(4);
    MeMegaPiDCMotor motor_12(12);

    //Inicializacion UART
    void usart_init(void){
    UCSR2B =(1<<RXEN2)|(1<<TXEN2);  //Enable receiver
    UCSR2C =(1<<UCSZ21)|(1<<UCSZ20);  //8 bits
  
    //Desire bps = (clk/16(X+1))
    UBRR2L =103; //Valor de X para 9600 bps
    }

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

    void stop_motor(){
    PORTC  =  0b00000000; // Input1 e Input2 de M1, M2 y M4
    PORTG  =  0b00000000; // Input1 e Input2 de M3
    }

    void setup(){
  
    // Inicializar puertos salida
    DDRC = 0xff;
    DDRG = 0xff;
    //Declaracion de salida (setup motores)
    DDRB = (1<<5)|(1<<6); 
    DDRH = (1<<4)|(1<<5);
  
    //Inicializa UART
    usart_init();

    //Creación de la queue
    myQueue = xQueueCreate(1, sizeof(unsigned char));

    //Creación de tareas
    xTaskCreate(vSenderTask, "SONG SENDER", 100, NULL, 2, NULL);
    xTaskCreate(vReceiverTask, "RECEIVER TASK", 100, NULL, 2, NULL);
    xTaskCreate(vMotores, "MOTORS MOVEMENT", 100, NULL, 1, &vMotoresHandle);
  
    //Declaracion de motores
    TCCR1A = 0xA1; //PB5 y PB4 Y WGMn1 y WGMn0 (01)
    TCCR1B = 0x0C; //PH4 y PH5 y WGMn1 y WGMn0 (01)
    TCCR4A = 0x29; //WGMn3 y WGMn2 (01) Preescaler 1/255
    TCCR4B = 0x0C; //WGMn3 y WGMn2 (01) Preescaler 1/255
  
    //Se determina el valor del PWM
    OCR1A = 128;  
    OCR1B = 128;  
    OCR4B = 128;  
    OCR4C = 128;  

    //Interrupciones
    sei();
    }

    void vMotores(void * pvParameters){
    //Recibe datos por el UART para movimiento
    while(1){
    while(!(UCSR2A&(1<<RXC2))); //Wait until new data
    ch = UDR2;
      
    if(ch == 'f'){
      forward();
    }
    else if(ch == 'b'){
      backward();
    }
    else if(ch == 'r'){
      right();
    }
    else if(ch == 'l'){
      left();
    }
    else if(ch == 's'){
      stop_motor();
    } 
    vTaskDelay(pdMS_TO_TICKS(100));
    }
    }

    //Funcion de sensores de colisión y envía datos a la queue
    void vSenderTask(void * pvParameters)
    {
    unsigned char valueToSend;
    BaseType_t qStatus; //Tipo de dato que se ajusta a la arquitectura del equipo
    const TickType_t xTicksToWait = pdMS_TO_TICKS(100);

    while(1)
    {
    //Sensores de colisión
    if((collision_65.isCollision())  ||  (collision_66.isCollision())){
    valueToSend = 'R'; //Retrocede 1 cancion
    //Envia valueToSend a la Queue
    qStatus = xQueueSend(myQueue, &valueToSend, portMAX_DELAY);
    
      if(qStatus == pdPASS)
      {
        vTaskSuspend(vMotoresHandle); //Suspende funcion de motores
        motor_flag_stop = true;
        stop_motor();                 //Detiene los motores
        rgbled_67.setColor(100, 0, 0);
        rgbled_67.show();
        rgbled_68.setColor(100, 0, 0);
        rgbled_68.show();
        }
    //Sensores de barrera
    }else if(barrier_60.isBarried()|| barrier_61.isBarried()|| barrier_62.isBarried()){
    valueToSend = 'A'; //Avanza una cancion
    //Envia valueToSend a la Queue
    qStatus = xQueueSend(myQueue, &valueToSend, portMAX_DELAY);
    
      if(qStatus == pdPASS)
      {
        vTaskSuspend(vMotoresHandle); //Suspende funcion de motores
        motor_flag_stop= true;
        stop_motor();                 //Detiene los motores
        rgbled_68.setColor(0, 100, 0);
        rgbled_68.show();
        rgbled_67.setColor(0, 100, 0);
        rgbled_67.show();
      }
    }else{
      valueToSend = 'D'; //Default case
      //Envia valueToSend a la Queue
      qStatus = xQueueSend(myQueue, &valueToSend, portMAX_DELAY);
      if(motor_flag_stop){
        vTaskResume(vMotoresHandle);  //Resume funcion de motores
        motor_flag_stop = false;
      } 
    }
    //necessary for the operation of the serial monitor
    vTaskDelay(pdMS_TO_TICKS(100));
    }
    }
     //Funcion que recibe datos de la queue
     void vReceiverTask(void * pvParameters)
     {
     unsigned char valueReceived;
     BaseType_t qStatus;
     const TickType_t xTicksToWait = pdMS_TO_TICKS(100);

   while(1)
   {
    //Recibe valueReceived de la Queue
    qStatus = xQueueReceive(myQueue, &valueReceived, portMAX_DELAY);

    if(qStatus == pdPASS){
    USART_send((unsigned char *)valueReceived); //Envia a través del UART
    }
    vTaskDelay(pdMS_TO_TICKS(100));
    }
    }

    //Funcion que envia datos por el UART
    void USART_send (unsigned char ch){
      while (!(UCSR2A &(1<< UDRE2))); //WAIT UNTIL UDR2 IS EMPTY
      UDR2 = ch;                      //TRANSMIT CH
    }

    void loop(){
      rgbled_68.setColor(0, 0, 100);
      rgbled_68.show();
      rgbled_67.setColor(0, 0, 100);
      rgbled_67.show();
      _delay_ms(200);
    }

## ESP32
El ESP32 fue utilizado  como un intermediario entre el robot MBot Mega y la RaspBerry Pi 4 para hacer la conexión entre ambos microcontroladores a través de la base de datos Firebase (referir a la primera imagen para más detalles de la conexión).
### Código


## Acceso directo
Dentro del mismo proyecto creamos un acceso directo en el escritorio, simulando el uso de una aplicación en la cual se abre solo dando clic en el acceso directo y no escribiendo código en la terminal. El primer archivo tiene la extensión ".desktop", en este definimos el nombre del acceso directo, comentarios, la imagen y el archivo a ejecutar.

    #!/bin/bash
    [Desktop Entry]
    Name = Interfaz Mbot
    Comment = My application of Diseno en chip
    Icon = /home/roboinges/Downloads/coche.png
    Exec = /home/roboinges/Documents/Diseno_en_chip/com
    Type = Application
    Encoding = UTF-8
    Terminal = False

El segundo archivo tiene la extensión ".sh", en este archivo el cual se ejecutara con el anterior, tiene solo 2 lineas de código en las cuales en una cambia la dirección a la ruta donde se encuentra la interfaz y en la otro ejecuta el código.

    #!/bin/bash
    cd "/home/roboinges/Documents/Diseno_en_chip/mp3_player"
    python3 p4.py `

Los dos documentos que creamos contienen funciones propias de linux, por lo que se requiere darle los permisos necesarios a los archivos con el siguiente comando: 

    chmod 777 [nombre_archivo]

y para correr el script se escribe este comando:

    ./[nombre_archivo]

<img width="307" alt="image" src="https://github.com/Ulishh/Diseno_de_sistemas_en_chip/assets/105245957/537351f0-626f-486c-81d8-824501bc434f">
![acceso_directo](https://github.com/Ulishh/Diseno_de_sistemas_en_chip/assets/105245957/772886a4-7586-424d-affe-0bbfa4d78205)

## Resultados

<img width="319" alt="image" src="https://github.com/Ulishh/Diseno_de_sistemas_en_chip/assets/105245957/87d7d6f6-d7e4-42ec-bd72-9db12604e5df">
<img width="294" alt="image" src="https://github.com/Ulishh/Diseno_de_sistemas_en_chip/assets/105245957/ef8d6544-4662-4fe0-b662-51cde549342a">
<img width="270" alt="image" src="https://github.com/Ulishh/Diseno_de_sistemas_en_chip/assets/105245957/794c43db-92ff-4992-a866-5bc1400d1a75">
<img width="275" alt="image" src="https://github.com/Ulishh/Diseno_de_sistemas_en_chip/assets/105245957/88a0120b-ad14-40a2-b4ff-287bd0ea7165">

### Video
[Link]