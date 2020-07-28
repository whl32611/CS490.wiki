# Description
Created an App that connects to an Arduino Uno sensor with an Android App.
# Setup Picture
https://drive.google.com/file/d/1VH3KfqKzZAZZEYZYNdVws1VsWYFZKL_k/view?usp=sharing

https://drive.google.com/file/d/13ZamZwQKYP3G8V51EFjzfEhtb1Zbypj0/view?usp=sharing

https://drive.google.com/file/d/13YOFUPP-XtPd8NcUlj0QH2oyA8QNHP78/view?usp=sharing
# Code
int sensorValue;

void setup(){

Serial.begin(9600); // sets the serial port to 9600 } void loop(){sensorValue = analogRead(A0); // read analog input pin 0

Serial.print(sensorValue); // prints the value read Serial.print("\n");

delay(1000); // wait 400ms for next reading }
# Lessons Learned
Learned Android App MIT software
Learned Bluetooth HC-05
Continued Arduino knowledge