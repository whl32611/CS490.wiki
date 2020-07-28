# Description
The task for this lesson was to interface Raspberry Pi with the Arduino. The Arduino was set up with a temperature sensor and was then connected to the Raspberry Pi to read its output.

Twitter Bot pending approval

# Set-up Picture
https://drive.google.com/file/d/14q74M8zf0-0NGfOAaSPkN7MWWYp8LVlS/view?usp=sharing

# Python Code
`{ import serial import RPi.GPIO as GPIO import time

ser=serial.Serial("/dev/ttyACM0",9600) #change ACM number as found from ls /dev/tty/ACM* ser.baudrate=9600

def blink(pin): //Blink function GPIO.output(pin,GPIO.HIGH) time.sleep(1) GPIO.output(pin,GPIO.LOW) time.sleep(1) return

GPIO.setmode(GPIO.BOARD) GPIO.setup(11,GPIO.OUT) while True: //Reads serial input from arduino read_ser=ser.readline() command=read_ser.decode('ASCII') print(command) blink(11)

Arduino Code
#include <DHT.h>

#define DHTPIN 7 // what pin we're connected to #define DHTTYPE DHT11 // DHT 22 (AM2302) DHT dht(DHTPIN, DHTTYPE); //// Initialize DHT sensor for normal 16mhz Arduino

int chk; float hum; //Stores humidity value float temp; //Stores temperature value

String data="Hello From Arduino!";

void setup() { // put your setup code here, to run once: Serial.begin(9600); dht.begin();

}

void loop() {

delay(2000); //Read data and store it to variables hum and temp hum = dht.readHumidity(); temp= dht.readTemperature(); // put your main code here, to run repeatedly: Serial.print("Humidity: "); Serial.println(hum);//data that is being Sent Serial.print("Temperature: "); Serial.println(temp); delay(200); }

# Lessons Learned
How to interface Arduino with the Raspberry Pi
Serial read and Serial Write *Install OS on Raspberry Pi