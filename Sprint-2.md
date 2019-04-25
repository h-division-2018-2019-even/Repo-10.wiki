# Building Phase
## Subsystem Name: DIGGING AND STORING

## Fabrication Plan:
1. Fabrication of a Metal Sheet into a sharp digger which can also be used as storage.
2. Drilling holes on the Metal Digger to attach the metal Servo motor and a shaft.
3. Fixing the metal servo motor to the Digger.
4. Integration of the Servo motor with Arduino through electronic connections.

## Interaction Aspect Details:
1. Material Interaction: Components and Base structure
Metal Sheet, 6 mm Bolt(for shaft) Arduino Mega 2560, Metal Servo Motor, Jumper Wires for connection, Bread Board, Bluetooth Module.
2. Data Interaction:
Program uploaded on Arduino IDE and App created using MIT Inventor App through which commands can be given to rotate the digger at angles to dig and to store.
3. Energy Interaction:
12 V Battery gives the power supply to the motors and 5V supply from laptop/power bank/Adapter is given to Arduino.

# Program:

#include <Servo.h>

Servo myservo;

int pos=0;

void setup()

{

    myservo.attach(10);
    Serial.begin(9600);
}

 

void loop()

{

  char data=Serial.read();

   else if(data=='6')
   {

     Serial.println("STORE");
     for (pos = 15; pos <= 110; pos += 1) { // goes from 0 degrees to 180 degrees
    // in steps of 1 degree
    myservo.write(pos);              // tell servo to go to position in variable 'pos'
    delay(15);                       // waits 15ms for the servo to reach the position
  }
   }

   else if(data=='5')
   {

    Serial.println("DIG");
    for (pos = 120; pos >= 0; pos -= 1) { // goes from 180 degrees to 0 degrees
    myservo.write(pos);              // tell servo to go to position in variable 'pos'
    delay(15);                       // waits 15ms for the servo to reach the position
  }
   }
    }
## Built Subsystem Photo:
   ![](https://github.com/h-division-2018-2019-even/Repo-10/blob/master/IMG_20190425_134813.jpg)