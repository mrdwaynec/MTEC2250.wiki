const int ledPin = 13;
const int ledPin2 = 12;
const int switchPin = 2;
int switchRead = 0;
boolean pressing = false;
int counter = 0;

void setup() {
  // put your setup code here, to run once:
  pinMode(ledPin, OUTPUT);
  pinMode(switchPin, INPUT);
  Serial.begin(9600);                    //Serial read will begin at 9600 BAUD
}

void loop() {
  switchRead = digitalRead(switchPin);

 if (switchRead == 1) {
  pressing = true;

 
 }
 if (switchRead == 0 && pressing == true) {
  pressing = false;
  counter++;
  Serial.println(counter);
 }
 if (counter == 1) {
  digitalWrite(ledPin, HIGH);
  digitalWrite(ledPin2, LOW);
 } else if(counter == 2) {
   digitalWrite(ledPin, LOW);
  digitalWrite(ledPin2, HIGH);
 }else {
  counter = 0;
   digitalWrite(ledPin, LOW);
  digitalWrite(ledPin2, LOW);
 }
}
