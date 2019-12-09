## sprint 1
![IMG-20191209-WA0004](https://user-images.githubusercontent.com/54528725/70417064-72ab7300-1a86-11ea-8ab8-6127ff105539.jpg)
## sprint 2
![IMG-20191209-WA0005](https://user-images.githubusercontent.com/54528725/70417065-72ab7300-1a86-11ea-8141-913a1074450e.jpg)
## sprint 3
![IMG-20191209-WA0003](https://user-images.githubusercontent.com/54528725/70417067-73440980-1a86-11ea-8b87-c921231b98c6.jpg)

void setup()
{
pinMode(2,OUTPUT);
pinMode(3,OUTPUT);
pinMode(4,OUTPUT);
pinMode(5,OUTPUT);
pinMode(6,OUTPUT);
pinMode(7,OUTPUT);
pinMode(8,OUTPUT);
pinMode(9,OUTPUT);
pinMode(24,INPUT);
pinMode(26,INPUT);
pinMode(28,INPUT);
pinMode(30,INPUT);
Serial.begin(9600);
}
void loop()
{  
 if (digitalRead(24)==0)
  {
    digitalWrite(2,HIGH);
    digitalWrite(3,LOW);
    digitalWrite(4,HIGH);
    digitalWrite(5,HIGH);
    digitalWrite(6,HIGH);
    digitalWrite(7,HIGH);
    digitalWrite(8,HIGH);
    digitalWrite(9,HIGH);
   delay(1000);
  }
 else if (digitalRead(26)==0)
  {
    digitalWrite(2,HIGH);
    digitalWrite(3,HIGH);
    digitalWrite(4,LOW);
    digitalWrite(5,HIGH);
    digitalWrite(6,HIGH);
    digitalWrite(7,HIGH);
    digitalWrite(8,HIGH);
    digitalWrite(9,HIGH);
    delay(1000);
  }
 else if (digitalRead(28)==0)
  {
    digitalWrite(2,HIGH);
    digitalWrite(3,HIGH);
    digitalWrite(4,HIGH);
    digitalWrite(5,HIGH);
    digitalWrite(6,LOW);
    digitalWrite(7,HIGH);
    digitalWrite(8,HIGH);
    digitalWrite(9,HIGH);
    delay(1000);
  }
 else if (digitalRead(30)==0)
  {
    digitalWrite(2,HIGH);
    digitalWrite(3,HIGH);
    digitalWrite(4,HIGH);
    digitalWrite(5,HIGH);
    digitalWrite(6,HIGH);
    digitalWrite(7,HIGH);
    digitalWrite(8,LOW);
    digitalWrite(9,HIGH);
    delay(1000);
  }
    else
    {
      digitalWrite(2,HIGH);
    digitalWrite(3,HIGH);  
    digitalWrite(4,HIGH);
    digitalWrite(5,HIGH);
    digitalWrite(6,HIGH);
    digitalWrite(7,HIGH);
    digitalWrite(8,HIGH);
    digitalWrite(9,HIGH);
    delay(750);
     
    }
   
  }    

## sprint 4
![IMG-20191209-WA0006](https://user-images.githubusercontent.com/54528725/70417445-45ab9000-1a87-11ea-95e1-8461bb7c4558.jpg)
