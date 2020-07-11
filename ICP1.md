Welcome to the CS490 wiki!
# Description
Create a simple blinking circuit using an Arduino Uno.

***
# Setup Picture

***


https://media.discordapp.net/attachments/725846964591132802/727319058906611762/image0.jpg?width=508&height=677
# Code

***

void setup() {
  pinMode(1, OUTPUT);
  pinMode(2, OUTPUT);
  pinMode(3, OUTPUT);
  pinMode(4, INPUT);
}

void loop() {
  int switchState = digitalRead(4);
  
  if(switchState == LOW) {
  // the button is not pressed

  digitalWrite(1, HIGH); // green LED
  digitalWrite(2, LOW); // red LED
  digitalWrite(3, LOW); // red LED
  }

  else {
  digitalWrite(1, LOW);
  digitalWrite(2, LOW);
  digitalWrite(3, HIGH);

  delay(100); // wait for a 100 seconds
  digitalWrite(2, HIGH);
  digitalWrite(3, LOW);
  delay(100);
  }
}
# Lessons Learned
* Arduino
* breadboard
* LEDs
* It is good practice for physical debugging and coding.