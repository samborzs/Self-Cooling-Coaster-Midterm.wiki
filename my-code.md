    int peltier = 3;
    int power = 0;
    //int peltier_level = map(power, 0, 99, 255, 255);
    const int buttonPin = 6;  

    int buttonState = 0;

    void setup() {
        pinMode(peltier, OUTPUT);
        pinMode(buttonPin, INPUT);
        Serial.begin(9600);
    }

    void loop() {
      buttonState = analogRead(buttonPin);
     if(buttonState = HIGH){

      power = 99; 
      analogWrite(99, 255);
  
     }

     else if(buttonState = LOW){
      power = 0;
      analogWrite(0, 0);
     }
    //  Serial.print("Power=");
    //Serial.print(power);
    //Serial.print(" PLevel=");
    //Serial.println(peltier_level);
    }
