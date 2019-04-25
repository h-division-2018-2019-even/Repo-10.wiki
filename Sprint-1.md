# Building Phase
## Subsystem Name: MOVEMENT

## Fabrication Plan:
1. Construction of the base with Foam Sheet(8mm)
2. Drilling holes and fixing metal clamps.
3. Fixing the 60 rpm DC Motors and dummy shafts to the metal clamps.
4. Connections with the 2 channel relay and integrating it with Arduino  Mega 2560.

## Interaction Aspect Details:
1. Material Interaction: Components and Base structure
Foam Board(8mm), Arduino Mega 2560, 2 channekl relays(2), 2 DC Motors(60 rpm), Jumper Wires for connection, Bread Board, Bluetooth Module.
2. Data Interaction:
Program uploaded on Arduino IDE and App created using MIT Inventor App through which commands can be given to move forward, backwards, right, left or stop.
3. Energy Interaction:
12 V Battery gives the power supply to the motors and 5V supply from laptop/power bank/Adapter is given to Arduino.

# Program:

 void setup()

{  

  pinMode(12,OUTPUT);

  pinMode(13,OUTPUT);

  pinMode(8,OUTPUT);

  pinMode(9,OUTPUT); 

  Serial.begin(9600);
}

void loop()
{

  char data=Serial.read();

  if(data=='2')

   {
    
    Serial.println("FORWARD");
    digitalWrite(12,LOW);
    digitalWrite(13,HIGH);
    digitalWrite(8,LOW);
    digitalWrite(9,HIGH);
   }

 else if(data=='1')
   {

    Serial.println("BACKWARD");
    digitalWrite(12,HIGH);
    digitalWrite(13,LOW);
    digitalWrite(8,HIGH);
    digitalWrite(9,LOW);
   }

  else if(data=='3')
   {

    Serial.println("RIGHT");
    digitalWrite(12,HIGH);
    digitalWrite(13,HIGH);
    digitalWrite(8,LOW);
    digitalWrite(9,HIGH);
   }

  else if(data=='4')
   {

    Serial.println("LEFT");
    digitalWrite(12,LOW);
    digitalWrite(13,HIGH);
    digitalWrite(8,HIGH);
    digitalWrite(9,HIGH);
   }

  else if(data=='0')
   {

    Serial.println("STOP");
    digitalWrite(12,HIGH);
    digitalWrite(13,HIGH);
    digitalWrite(8,HIGH);
    digitalWrite(9,HIGH);
   }

## Built Subsystem Photo:

### CIRCUIT:
![](https://github.com/h-division-2018-2019-even/Repo-10/blob/master/IMG_20190425_134723.jpg)

![](https://github.com/h-division-2018-2019-even/Repo-10/blob/master/IMG_20190425_134739.jpg)