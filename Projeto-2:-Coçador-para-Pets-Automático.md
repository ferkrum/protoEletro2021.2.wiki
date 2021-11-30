# Coçador para Pets Automático

É muito comum gatos e cachorros gostarem de se esfregar em móveis e objetos ásperos. Tal ato alivia o stress de coceiras e incomodações, além de ser saudável para a troca e renovação dos pelos. <br>

Neste projeto foi desenvolvido um protótipo de um coçador automático para pets utilizando arduino. <br>
Foram utilizados 2 arduinos e 2 servo motores. <br>
A utilização dos dois arduinos pois não tinha uma fonte externa de 5v para alimentar os servo motores separamdamente. <br>

Para o coçador foram usadas duas escovas simples de limpeza domiciliar e baixo custo, que são rotacionados, cada um, por um servo motor. <br>

Na ideia inicial do projeto seria com um botão para ligar e desligar as escovas porém, não foi possível seguir dessa maneira por conta dos botões do kit não estarem funcionando. No fim, para ligar o protótipo, basta ligar os dois arduinos separadamente. <br>
Feito isso, as duas escovas começam a rotacionar com o auxilio dos servo motores, sendo a rotação de 0º a 90º.


***

## Aluno responsável pelo projeto: 

 Beatriz Severo <br>

***

## Documentos:

* [doc1](https://docs.google.com/document/d/1wERMKO8cZRB0jXZ1vh7orzqsyQSpc9O5PbwW9rx77AY/edit?usp=sharing)


## Vídeos:

* [Apresentação do projeto em vídeo GrauB](https://link)
[https://imgur.com/gallery/YneEL3S](Imagens do Projeto)


***

## Histórico de desenvolvimento: 



S13: Criação desse documento.
S14: Código
```
#include <Servo.h>

#define SERVO_1 5 // Porta Digital 6 PWM
#define SERVO_2 6 // Porta Digital 6 PWM
#define POSICAO_INICIAL 0
#define POSICAO_FINAL 90

  
Servo s_1; // Variável Servo 1
Servo s_2; // Variável Servo 2
int pos; // Posição Servos

void setup ()
{
  s_1.attach(SERVO_1);
  s_2.attach(SERVO_2);
  //  Serial.begin(9600);
  // Inicia as posições do servo motor na posição 0
  s_1.write(0);
  s_2.write(0);
}


void giroInicial(){
  for(pos = POSICAO_INICIAL; pos < POSICAO_FINAL; pos+=2){
    s_1.write(pos);
    s_2.write(pos);
    delay(5);
  }
}

void giroFinal(){
  for(pos = POSICAO_FINAL; pos >= POSICAO_INICIAL; pos-=2){
    s_1.write(pos);
    s_2.write(pos);
    delay(5);
  }
}


void loop(){
  giroInicial();
  delay(100); //meio segundo
  giroFinal();
}
```
S15: Imagens do protótipo
![](https://i.imgur.com/EIJap6x.jpg)
![](https://i.imgur.com/47fYVnM.jpeg)
![](https://i.imgur.com/xzs2PII.jpeg)
![](https://i.imgur.com/eSvPf7D.jpeg)
![](https://i.imgur.com/vJl8hD3.jpeg)

S16:  
s17: Entrega do projeto / Apresentação.

***

Referências: 

* [Ref1](https://vimeo.com/330273294)

* [Ref2](https://vimeo.com/330273294)

