#include<Servo.h>


int trigPin=8;


int echoPin=9;


Servo myservo1;


Servo myservo2;


void setup() {


Serial.begin(9600);


pinMode(4,OUTPUT);


pinMode(5,OUTPUT);


pinMode(trigPin,OUTPUT);


pinMode(echoPin,INPUT);


myservo1.attach(2);


myservo2.attach(3);/

/ put your setup code here, to run once:
}

void loop() { 
 
long duration,distance;


 digitalWrite(trigPin,HIGH);


 delayMicroseconds(1000);


digitalWrite(trigPin,LOW); 


duration=pulseIn(echoPin,HIGH);


distance=(duration/2)/29.1;


Serial.print(distance);



delay(10);               

if((distance>11))


{
  digitalWrite(4,HIGH);


  digitalWrite(5,LOW);
}
else if(distance<9)
{
  digitalWrite(4,LOW);


  digitalWrite(5,LOW);


delay(2000); 

 
 myservo1.write(0);


  myservo1.write(120);


  delay(2000);


  myservo2.write(0);


  myservo2.write(120);
  delay(2000);
}


  else 
  {
    digitalWrite(4,LOW);


  digitalWrite(5,LOW);


delay(2000);  


  myservo1.write(120);


  myservo1.write(0);


  delay(2000);


  myservo2.write(120);


  myservo2.write(0);


  delay(2000);


   myservo1.write(0);


  myservo1.write(120);


  delay(2000);


  myservo2.write(0);


  myservo2.write(120);


  delay(2000);


  }
   // put your main code here, to run repeatedly:
}
