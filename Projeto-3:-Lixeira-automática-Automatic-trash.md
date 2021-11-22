# Lixeira automática

(O que faz o projeto, quais tecnologias usa, como o usuário controla ele? Qual o comportamento esperado do produto?)

O que o projeto faz?
1° A lixeira abre a tampa somente quando sua mão estiver próxima do sensor
2° Será possível medir a quantidade de lixo que à no recipiente, dividido em três fazes (vazio/médio/cheio), os indicadores visíveis serão leds coloridos.

Quais tecnologias usa? 
02 Sensores ultrassônicos, 01 servo motor, 01 Arduino UNO , 03 leds e 03 resistores.     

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


![Lixeira automática ](https://hackster.imgix.net/uploads/attachments/927192/photo4922607222656182443_NQlU0aM9fM.jpg?auto=compress%2Cformat&w=680&h=510&fit=max)

#include  <Ultrasonic.h>
#include  <Wire.h>
#include  <LiquidCrystal_I2C.h>
#include  <Servo.h>

#define SERVO 5
#define pino_trigger 7
#define pino_echo 6
#define capacidade 10

Servo  s ; 
 pos int ,  qte = 0 ;
 
LiquidCrystal_I2C  lcd ( 0x27 , 2 , 1 , 0 , 4 , 5 , 6 , 7 , 3 ,  POSITIVO );

Ultrassônico  ultrassônico ( pino_trigger ,  pino_echo );
 
void  setup () 
{
  pinMode ( 8 ,  SAÍDA );
  pinMode ( 9 ,  SAÍDA );
  pinMode ( 12 ,  SAÍDA );
  s . anexar ( SERVO );
  s . escrever ( 180 );
  lcd . começar  ( 16 , 2 );
}
 
void  loop ()
{
  if ( qte < capacidade ) {
    digitalWrite ( 8 ,  1 );
    digitalWrite ( 9 ,  0 );
    digitalWrite(12, 0);
    lcd.setCursor(0,0);
    lcd.print("Me Jogue um Lixo");
    lcd.setCursor(0,1);
    lcd.print("Num de lixos: ");
    lcd.setCursor(15,1);
    lcd.print(qte);
  }
  
  else{
    digitalWrite(8, 0);
    digitalWrite(9, 1);
    lcd.clear();
    lcd.setCursor(0,0);
    lcd.print("Estou Lotado :(");
    lcd.setCursor(3,1);
    lcd.print("Me Troque");
    digitalWrite(12, 1);
  }
  
  float cmMsec;
  long microsec = ultrasonic.timing();
  cmMsec = ultrasonic.convert(microsec, Ultrasonic::CM);
  
if(cmMsec<15 && qte<capacidade){
   for(pos = 300; pos >0; pos--){
      s.write(pos);
      delay(5);
   }
  delay(1500);
  
  para ( pos  =  0 ;  pos  <=  300 ;  pos ++ ) {
      s . escrever ( pos );
      atraso ( 5 );
  }
  
  qte ++ ;
  }
  atraso ( 200 );
}



S15: Componentes valores:

02 Sensor Ultrassônico R$ 35,00 cada;

Micro Servo R$ 26,00;

3 leds R$ 0,65 cada;

3 Resistores 1K R$ 0,20 cada;

Placa Arduino + cabo USB R$40,00;

Cabo Macho x fêmea e Fêmea x Fêmea R$ 1,00 cada;

Placa de ensaio R$ 19,00 (opcional);

Lixeira de pedal 7 Litros R$ 26,00.

Total: R$ 203,55 



Modelo da lixeira 
![modelo](https://www.google.com/search?q=lixeira+quadrada+de+pedal+7+litros&sxsrf=AOaemvLeVlkNQp_yPGQdlFfgYUkmvbZ4ww:1637541867652&source=lnms&tbm=isch&sa=X&ved=2ahUKEwjaxc3q3qr0AhUfpJUCHUmrDd8Q_AUoAnoECAEQBA&biw=1517&bih=631&dpr=0.9#imgrc=cBkhxqHjwGsxVM&imgdii=lNCaX93OsQBjQM)



S16:  
s17: Entrega do projeto / Apresentação.

***

Referências: 

* [Ref1](https://vimeo.com/330273294)

* [Ref2](https://vimeo.com/330273294)

