**The code**
const int ledPinG = 2;       // the number of the LED pin
const int ledPinR = 3;  
const int ledPinB = 4;  
const int buttonPin =  5;      // the number of the pushbutton pin 

// variables will change:
int buttoncounter=0;
int buttonState = 0;         // variable for reading the pushbutton status
boolean buttonpressing= false;
void setup() {
  Serial.begin(9600);
  // initialize the LED pin as an output:
  pinMode(ledPinG, OUTPUT);
  pinMode(ledPinR, OUTPUT);
  pinMode(ledPinB, OUTPUT);
  
  // initialize the pushbutton pin as an input:
  pinMode(buttonPin, INPUT);
}

void loop() {
  // read the state of the pushbutton value:
  buttonState = digitalRead(buttonPin);

  // check if the pushbutton is pressed.
  // if it is, the buttonState is HIGH:
  if (buttonState == HIGH) {
    // turn LED on:
    buttonpressing=true;

  }
  
  if (buttonState == LOW && buttonpressing ==true){
    buttonpressing=false;
    buttoncounter++;
 
 if(buttoncounter==1){
    digitalWrite(ledPinR, HIGH);
    digitalWrite(ledPinG, LOW);
    digitalWrite(ledPinB, LOW);
    }
if(buttoncounter==2){
    digitalWrite(ledPinB, HIGH);
    digitalWrite(ledPinG, LOW);
    digitalWrite(ledPinR, LOW);
    }
    if(buttoncounter==3){
    digitalWrite(ledPinG, HIGH);
    digitalWrite(ledPinR, LOW);
    digitalWrite(ledPinB, LOW);
    }
    
    if(buttoncounter==4){
    digitalWrite(ledPinB, HIGH);
    digitalWrite(ledPinR,HIGH);
    digitalWrite(ledPinG,HIGH);
    }
  
    if(buttoncounter==5){
    digitalWrite(ledPinB, LOW);
    digitalWrite(ledPinR,LOW);
    digitalWrite(ledPinG,LOW);
    buttoncounter=0;
    }
    Serial.print("current buttoncounter: ");
    Serial.println(buttoncounter);
   
}
}