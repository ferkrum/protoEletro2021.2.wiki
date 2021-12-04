# Lixeira automática

![Imagem 1](https://i.imgur.com/JTm0rTRm.jpg)
![Imagem 2](https://i.imgur.com/0ACNRoqm.jpg)
![Imagem 3](https://i.imgur.com/EzL8myKm.jpg)

* O que o projeto faz?
1° A lixeira automática traz praticidade na abertura além de medir o volume para avisar você a hora de descartar.

* Quais tecnologias foram usadas? 
02 Sensores ultrassônicos, 01 servo motor, 01 Arduino UNO , 03 leds e 03 resistores.     

* Como o usuário controla?
É controlado apenas com a aproximação da sua mão na frente do sensor.

***

## Aluno responsável pelo projeto: 

 Caroline Adam Correia <br>

***

## Apresentação (PPT):
* [PPT]()

![Slide 1](https://i.imgur.com/sp6gBxdundefined.png)
![Slide 2](https://i.imgur.com/J8S5AmUundefined.png)
![Slide 3](https://i.imgur.com/n24bVvqundefined.png)
![Slide 4](https://i.imgur.com/KNq8J98undefined.png)
![Slide 5](https://i.imgur.com/1G7CpYKundefined.png)
![Slide 6](https://i.imgur.com/LoTCBckundefined.png)
![Slide 7](https://i.imgur.com/bpn3e5Kundefined.png)
![Slide 8](https://i.imgur.com/dDP1j6uundefined.png)
![Slide 9](https://i.imgur.com/os1fmoCundefined.png)
![Slide 10](https://i.imgur.com/1AyKRNSundefined.png)
![Slide 11](https://i.imgur.com/ndTQl0wundefined.png)
![Slide 12](https://i.imgur.com/CTXTlklundefined.png)

## Vídeos:

* [Apresentação do projeto em vídeo GrauB](https://link)

***

## Histórico de desenvolvimento: 


S13: Criação desse documento.
Imagens de referências

![Lixeira automática ](https://hackster.imgix.net/uploads/attachments/927192/photo4922607222656182443_NQlU0aM9fM.jpg?auto=compress%2Cformat&w=680&h=510&fit=max)

![Lixeira automática ](https://hackster.imgix.net/uploads/attachments/337553/dsc05194_sDcCjG6v9x.jpg?auto=compress%2Cformat&w=900&h=675&fit=min)


S14: Componentes valores:

02 Sensor Ultrassônico R$ 35,00 cada;

Micro Servo R$ 26,00;

3 leds R$ 0,65 cada;

3 Resistores 1K R$ 0,20 cada;

Placa Arduino + cabo USB R$40,00;

Cabo Macho x fêmea e Fêmea x Fêmea R$ 1,00 cada;

Placa de ensaio R$ 19,00 (opcional);

Lixeira de pedal 7 Litros R$ 26,00.

Total: R$ 203,55 


S15: Montagem:


S16: Programação:
// C++ code
//
/*
Sweep

by BARRAGAN <http://barraganstudio.com>
This example code is in the public domain.

modified 8 Nov 2013 by Scott Fitzgerald
http://www.arduino.cc/en/Tutorial/Sweep
*/

#include <Servo.h>
int pos = 0;
Servo servo_9;
int inches = 0;
int cm = 0;
//ultrassom #01
#define pino_trigger 4 
#define pino_echo 2 
//ultrassom #02
#define pino_trigger_u2 7 
#define pino_echo_u2 8 
//leds
#define led_verm 3
#define led_ama 12
#define led_branco 13


void setup()
{
Serial.begin(9600);
servo_9.attach(9);
pinMode(pino_trigger, OUTPUT);
pinMode(pino_echo, INPUT);

pinMode(pino_trigger_u2, OUTPUT);
pinMode(pino_echo_u2, INPUT);


pinMode(led_verm, OUTPUT);
pinMode(led_ama, OUTPUT);
pinMode(led_branco, OUTPUT);

servo_9.write(180);

}

void loop()
{

//servo_9.write(pos);

float tempo;
float distancia;

float tempo_u2;
float distancia_u2;

// ultrassom #01
//////// bloco de transmissão do sinal/////
digitalWrite(pino_trigger, HIGH);
delayMicroseconds(10);
digitalWrite(pino_trigger,LOW);
/////// bloco de recepção//////
tempo = pulseIn(pino_echo, HIGH);
distancia = (tempo*0.034029)/2;
///////////////////////////////

// ultrassom #02
//////// bloco de transmissão do sinal/////
digitalWrite(pino_trigger_u2, HIGH);
delayMicroseconds(10);
digitalWrite(pino_trigger_u2,LOW);
/////// bloco de recepção//////
tempo_u2 = pulseIn(pino_echo_u2, HIGH);
distancia_u2 = (tempo_u2*0.034029)/2;
///////////////////////////////

Serial.print("distancia #01: ");
Serial.println(distancia);

Serial.print("distancia #02: ");
Serial.println(distancia_u2);


if (distancia < 10)
{
//Serial.println("entupida");
digitalWrite(led_verm, HIGH);
digitalWrite(led_ama, LOW);
digitalWrite(led_branco, LOW);
//servo_9.write(0);
}
else if (distancia >= 10 && distancia < 40)
{
//Serial.println("media");
digitalWrite(led_verm, LOW);
digitalWrite(led_ama, HIGH);
digitalWrite(led_branco, LOW);
//servo_9.write(90);
}
else if (distancia >= 40 && distancia < 80)
{
//Serial.println("vazia");
digitalWrite(led_verm, LOW);
digitalWrite(led_ama, LOW);
digitalWrite(led_branco, HIGH);
//servo_9.write(180);
}

if (distancia_u2 < 40)
{
servo_9.write(180);
}
else
{
servo_9.write(0);
}

}


  
s17: Entrega do projeto / Apresentação.

***

Referências: 

* [Ref1](https://vimeo.com/330273294)

* [Ref2](https://vimeo.com/330273294)

