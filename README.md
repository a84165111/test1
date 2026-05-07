# test1
int TCRT5000PinL = A0;
int TCRT5000PinR = A4;
int HCSR04trigPin = 12;
int HCSR04echoPin = 11;

boolean TCRT5000_valL;
boolean TCRT5000_valR;
boolean flag_TCRT5000_L;

long duration, cm;
long speed;
unsigned long lastHCSR04Time = 0;
unsigned longflag_TCRT5000_L_triggertime;

void setup() {
  Serial.begin(9600);
  pinMode(TCRT5000PinL, INPUT_PULLUP);
  pinMode(TCRT5000PinR, INPUT_PULLUP);
  pinMode(HCSR04trigPin, OUTPUT);
  pinMode(HCSR04echoPin, INPUT);
}

void loop(){
  TCRT5000_sensorL();
  TCRT5000_sensorR();
  if (millis() - lastHCSR04Time >= 60){
    HCSR04_sensor();
    lastHCSR04Time = millis();
  }
  if (cm > 0 && cm < 20){
    stop();
    delay(500);
    right(140);
    delay(240);
    forward(150);
    delay(800);
    left(140);
    delay(300);
  }
  else{
    if (digitalRead(TCRT5000PinL) == 0 && !flag_TCRT5000_L){
      flag_TCRT5000_L = 1;
      flag_TCRT5000_L_triggertime = millis();
    }

    if (flag_TCRT5000_L){
      if (millis() - flag_TCRT5000_L_triggertime > 100){
        flag_TCRT5000_L = 0;
      }
    }

    if (flag_TCRT5000_L && digitalRead(TCRT5000PinR) == 0 ){
    stop();
    delay(500);
    right(180);
    delay(200);
    flag_TCRT5000_L = 0;
    }
    if(digitalRead(TCRT5000PinL) == 1 && digitalRead(TCRT5000PinR) == 1){
      forward(150);
      delay(1);
    }
    if(digitalRead(TCRT5000PinL) == 1 && digitalRead(TCRT5000PinR) == 0){
      right(150);
      delay(1);
    }
    if((digitalRead(TCRT5000PinL) == 0 && digitalRead(TCRT5000PinR) == 1){
      left(150);
      delay(1);
    }
  }
}
//黑線,TCRT5000_valL = 0
//白線,TCRT5000_valL = 1


void TCRT5000_sensorL(){
  TCRT5000_valL = digitalRead(TCRT5000PinL);
}

void TCRT5000_sensorR(){
  TCRT5000_valR = digitalRead(TCRT5000PinR);
}

void HCSR04_sensor(){
  digitalWrite(HCSR04trigPin, LOW);
  delayMicroseconds(5);
  digitalWrite(HCSR04trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(HCSR04trigPin, LOW);
  
  duration = pulseIn(HCSR04echoPin, HIGH, 30000);
  cm = (duration/2)/29.1;
}

void forward(int speed){
  analogWrite(5,speed);
  analogWrite(6,0);
  analogWrite(9,speed-19);
  analogWrite(10,0);
}

void right(int speed){
  analogWrite(5,0);
  analogWrite(6,speed);
  analogWrite(9,speed);
  analogWrite(10,0);
}

void left(int speed){
  analogWrite(5,speed);
  analogWrite(6,0);
  analogWrite(9,0);
  analogWrite(10,speed);
}

void stop(){
  analogWrite(5,0);
  analogWrite(6,0);
  analogWrite(9,0);
  analogWrite(10,0);
}
