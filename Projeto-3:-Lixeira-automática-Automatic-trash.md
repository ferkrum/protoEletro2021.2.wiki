# Lixeira automática

(O que faz o projeto, quais tecnologias usa, como o usuário controla ele? Qual o comportamento esperado do produto?)

O que o projeto faz?
1° A lixeira abre a tampa somente quando sua mão estiver próxima do sensor
2° Será possível medir a quantidade de lixo que à no recipiente, dividido em três fazes (vazio/médio/cheio), os indicadores visíveis serão leds coloridos.

Quais tecnologias usa? 
02 Sensores ultrassónicos, 01 servo motor, 01 Arduino UNO , 03 leds e 03 resistores.     

Como o usuário controla?
É controlado apenas com a aproximação da sua mão na frente do sensor.

***

## Aluno responsável pelo projeto: 

 Caroline Adam Correia <br>

***

## Documentos:


* [doc1](https://docs.google.com/document/d/1wERMKO8cZRB0jXZ1vh7orzqsyQSpc9O5PbwW9rx77AY/edit?usp=sharing)


## Vídeos:

* [Apresentação do projeto em vídeo GrauB](https://link)

***

## Histórico de desenvolvimento: 


S13: Criação desse documento.
Imagens de referências

![Lixeira automática ](https://hackster.imgix.net/uploads/attachments/927192/photo4922607222656182443_NQlU0aM9fM.jpg?auto=compress%2Cformat&w=680&h=510&fit=max)

![Lixeira automática ](https://hackster.imgix.net/uploads/attachments/337553/dsc05194_sDcCjG6v9x.jpg?auto=compress%2Cformat&w=900&h=675&fit=min)


S14: Alguns códigos de referência

![Lixeira automática ](https://hackster.imgix.net/uploads/attachments/337553/dsc05194_sDcCjG6v9x.jpg?auto=compress%2Cformat&w=900&h=675&fit=min)
#include  <Servo.h>

Servo  myservo ;
const  int  servo_pin  =  2 ;
const  int  trig_pin  =  3 ;
const  int  echo_pin  =  4 ;
const  int  inter_time  =  200 ;
 tempo  int =  0 ;

void  setup () 
{
  Serial . começar ( 9600 );
  myservo . anexar ( servo_pin ,  500 ,  2400 );
  myservo . escrever ( 90 );
  pinMode  ( trig_pin ,  OUTPUT );
  pinMode  ( echo_pin ,  INPUT );
  atraso ( 3000 );
} 

void  loop () 
{
   duração da flutuação ,  distância ;
  digitalWrite ( trig_pin ,  HIGH );
  delayMicroseconds ( 1000 );
  digitalWrite ( trig_pin ,  LOW );
  duração  =  pulseIn  ( echo_pin ,  HIGH );
  distância  =  ( duração / 2 ) / 29 ;
  Serial . imprimir ( distância );
  Serial . println ( "cm" );
  tempo  =  tempo  +  inter_time ;
  atraso ( inter_time );
  if  ( distância  <  10 )
  {
    para ( int  i  =  1500 ;  i  > =  1100 ;  i - = 25 ) {
      myservo . escreverMicrosegundos ( i );
      Serial . println ( "2" );
      atraso ( 100 );
    }
    atraso ( 1000 );
    para ( int  i  =  1100 ;  i  <=  1500 ;  i + = 25 ) {
      myservo . escreverMicrosegundos ( i );
      Serial . println ( "1" );
      atraso ( 100 );
    }
  }
}   
S15: 
S16:  
s17: Entrega do projeto / Apresentação.

***

Referências: 

* [Ref1](https://vimeo.com/330273294)

* [Ref2](https://vimeo.com/330273294)

