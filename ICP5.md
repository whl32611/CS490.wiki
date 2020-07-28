We used the Ultrasonic sensor to detect the distance between the sensor and an object. If the object comes within 200cm an LED bulb will light up and a buzzer will sound. The data collected (distance in cm and inches) will be then outputted in a text file using a Raspberry Pi.

#Set-Up Picture

(https://drive.google.com/file/d/16ZDrncHMwlaqOXP93ayIXxh8-lLTTLYE/view?usp=sharing

#Arduino

int trigPin = 12; // Trigger int echoPin = 11; // Echo const int buzzer = 9; int pin = 8; long duration, cm, inches;

void setup() { //Serial Port begin Serial.begin (9600); //Define inputs and outputs pinMode(trigPin, OUTPUT); pinMode(echoPin, INPUT); pinMode(buzzer, OUTPUT); pinMode(pin, OUTPUT);

}

void loop() { // The sensor is triggered by a HIGH pulse of 10 or more microseconds. // Give a short LOW pulse beforehand to ensure a clean HIGH pulse: digitalWrite(trigPin, LOW); delayMicroseconds(5); digitalWrite(trigPin, HIGH); delayMicroseconds(10); digitalWrite(trigPin, LOW); digitalWrite(pin, LOW);

// Read the signal from the sensor: a HIGH pulse whose // duration is the time (in microseconds) from the sending // of the ping to the reception of its echo off of an object.

pinMode(echoPin, INPUT); duration = pulseIn(echoPin, HIGH);

// Convert the time into a distance cm = (duration/2) / 29.1; // Divide by 29.1 or multiply by 0.0343 inches = (duration/2) / 74; // Divide by 74 or multiply by 0.0135

Serial.print(inches); Serial.print("in, "); Serial.print(cm); Serial.print("cm"); Serial.println();

if (cm < 200); { Serial.print("Too Close"); delay(1000); Serial.print("\n");

digitalWrite(pin, HIGH);

tone(buzzer, 1000); // Send 1KHz sound signal... delay(1000); // ...for 1 sec noTone(buzzer); // Stop sound... delay(1000); // ...for 1sec }

delay(250); }

Python
import serial

serial_port = '/dev/ttyACM0'; baudrate = 9600; write_to_file_path - "output.txt";

output_file = open(write_to_file_path, "w+"); ser = serial.Serial(serial_port, baudrate)

for i in range(10): line = ser.realine() line = line.decode("utf-8") print(line) output_file.write(line);

output_file.close();