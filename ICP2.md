# Description
In this project we will be creating a weather station that uploads data to the internet through ThingSpeak.

# Setup Picture
https://drive.google.com/file/d/1EP1HWczjteqY0iog9CMKSygQXmnKlYMi/view?usp=sharing

# Video
https://drive.google.com/file/d/15C8MBy796nWoXJ8VcX4HEtXKHS1ULYNA/view

# Code
#include "DHT.h" #define DHTPIN A2 #define DHTTYPE DHT11 #include <HP20x_dev.h> #include <KalmanFilter.h> #include "Arduino.h" #include "Wire.h" #include <SoftwareSerial.h> #define RX 2 #define TX 3 #include "ThingSpeak.h"

String AP = "the penthousepenthouse"; // AP NAME String PASS = "peeondafloor"; // AP PASSWORD String API = "OT56T32HV9Z1X3UJ"; // Write API KEY String HOST = "api.thingspeak.com"; String PORT = "80"; String field = "field1"; int countTrueCommand; int countTimeCommand; boolean found = false; int valSensor = 1; SoftwareSerial esp8266(RX,TX);

unsigned char ret = 0;

/* Instance */ KalmanFilter t_filter; //temperature filter KalmanFilter p_filter; //pressure filter KalmanFilter a_filter; //altitude filter

DHT dht(DHTPIN, DHTTYPE);

void setup() {

Serial.begin(9600); Serial.println("The Weather Station"); esp8266.begin(115200); // sendCommand("AT",5,"OK"); // sendCommand("AT+CWMODE=1",5,"OK"); // sendCommand("AT+CWJAP=""+ AP +"",""+ PASS +""",20,"OK");

{ HP20x.begin(); delay(100);

/* Determine HP20x_dev is available or not*/
ret = HP20x.isAvailable();
if (OK_HP20X_DEV == ret)
{
  Serial.println("HP20x is good.\n");
}
else
{
  Serial.println("HP20x is bad.\n");
}
}

}

void loop() { valSensor = getSensorData(); String getData = "GET /update?api_key="+ API +"&"+ field +"="+String(valSensor); sendCommand("AT+CIPMUX=1",5,"OK"); sendCommand("AT+CIPSTART=0,"TCP",""+ HOST +"","+ PORT,15,"OK"); sendCommand("AT+CIPSEND=0," +String(getData.length()+4),4,">"); esp8266.println(getData);delay(1500);countTrueCommand++; sendCommand("AT+CIPCLOSE=0",5,"OK"); }

int getSensorData(){ return random(1000); // Replace with your own sensor code }

void sendCommand(String command, int maxTime, char readReplay[]) { Serial.print(countTrueCommand); Serial.print(". at command => "); Serial.print(command); Serial.print(" "); while(countTimeCommand < (maxTime*1)) { esp8266.println(command);//at+cipsend if(esp8266.find(readReplay))//ok { found = true; break; }

countTimeCommand++;
}

if(found == true) { Serial.println("OYI"); countTrueCommand++; countTimeCommand = 0; }

if(found == false) { Serial.println("Fail"); countTrueCommand = 0; countTimeCommand = 0; }

found = false;

{ ///// UV////////////////////////////////
  int sensorValue;
  long  sum = 0;
  for (int i = 0; i < 1024; i++) // accumulate readings for 1024 times
  {
    sensorValue = analogRead(A0);
    sum = sensorValue + sum;
    delay(2);
  }
  long meanVal = sum / 1024; // get mean value
  Serial.print("The current UV index is:");
  Serial.print((meanVal * 1000 / 4.3 - 83) / 21); // get a detailed calculating expression for UV index in schematic files.
  Serial.print("\n");
  delay(20);
}/////////////////////////////////////


{ ////////////////////////////////////////////////////////////////
  delay(2000);
  float h = dht.readHumidity();
  float t = dht.readTemperature();
  float f = dht.readTemperature(true);

  if (isnan(h) || isnan(t) || isnan(f)) {
    Serial.println("Failed to read from DHT sensor!");
    return;
  }

  float hif = dht.computeHeatIndex(f, h);
  float hic = dht.computeHeatIndex(t, h, false);

  Serial.print("Humidity: ");
  Serial.print(h);
  Serial.print(" %\t");
  Serial.print("Temperature: ");
  Serial.print(t);
  Serial.print(" *C ");
  Serial.print(f);
  Serial.print(" *F\t");
  Serial.print("Heat index: ");
  Serial.print(hic);
  Serial.print(" *C ");
  Serial.print(hif);
  Serial.println(" *F");
  ThingSpeak.setField(1,h);
  ThingSpeak.setField(2,t);
  ThingSpeak.setField(3,f);
  ThingSpeak.setField(4,hic);
  ThingSpeak.setField(5,hif);
}
}

# Lessons Learned
The importance of Arduino Libraries
ThingSpeak Interface
The importance of writing short code (limited Uno Memory)