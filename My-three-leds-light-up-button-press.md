**The code**



_**const int ledPinG = 2;       // the number of the LED pin**_
_**const int ledPinR = 3;  **_
_**const int ledPinB = 4;  **_
_**const int buttonPin =  5;      // the number of the pushbutton pin **_

_**// variables will change:**_
_**int buttoncounter=0;**_
_**int buttonState = 0;         // variable for reading the pushbutton status**_
_**boolean buttonpressing= false;**_
_**void setup() {**_
  _**Serial.begin(9600);**_
  _**// initialize the LED pin as an output:**_
  _**pinMode(ledPinG, OUTPUT);**_
  _**pinMode(ledPinR, OUTPUT);**_
  _**pinMode(ledPinB, OUTPUT);**_
  
  _**// initialize the pushbutton pin as an input:**_
  _**pinMode(buttonPin, INPUT);**_
_**}**_

_**void loop() {**_
  _**// read the state of the pushbutton value:**_
  _**buttonState = digitalRead(buttonPin);**_

  _**// check if the pushbutton is pressed.**_
  _**// if it is, the buttonState is HIGH:**_
  _**if (buttonState == HIGH) {**_
    _**// turn LED on:**_
    _**buttonpressing=true;**_

  _**}**_
  
  _**if (buttonState == LOW && buttonpressing ==true){**_
    _**buttonpressing=false;**_
    _**buttoncounter++;**_
 
 _**if(buttoncounter==1){**_
    _**digitalWrite(ledPinR, HIGH);**_
    _**digitalWrite(ledPinG, LOW);**_
    _**digitalWrite(ledPinB, LOW);**_
    _**}**_
_**if(buttoncounter==2){**_
    _**digitalWrite(ledPinB, HIGH);**_
    _**digitalWrite(ledPinG, LOW);**_
    _**digitalWrite(ledPinR, LOW);**_
    _**}**_
    _**if(buttoncounter==3){**_
    _**digitalWrite(ledPinG, HIGH);**_
    _**digitalWrite(ledPinR, LOW);**_
    _**digitalWrite(ledPinB, LOW);**_
    _**}**_
    
    _**if(buttoncounter==4){**_
    _**digitalWrite(ledPinB, HIGH);**_
    _**digitalWrite(ledPinR,HIGH);**_
    _**digitalWrite(ledPinG,HIGH);**_
    _**}**_
  
    _**if(buttoncounter==5){**_
    _**digitalWrite(ledPinB, LOW);**_
    _**digitalWrite(ledPinR,LOW);**_
    _**digitalWrite(ledPinG,LOW);**_
    _**buttoncounter=0;**_
    _**}**_
    _**Serial.print("current buttoncounter: ");**_
    _**Serial.println(buttoncounter);**_
   
_**}**_
_**}**_