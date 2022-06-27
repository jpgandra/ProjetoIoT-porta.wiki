#include<WiFi.h>
#include<HTTPClient.h>
#include<ESP32Servo.h>
#include<LiquidCrystal_I2C.h>
const char* ssid = "Wokwi-GUEST";
const char* password = "";
const char* host = "api.thingspeak.com";
const String APIkeyWrite = "escrevaSuakeyWrite";
const String APIkeyRead = "escrevaSuakeyRead";
const String UltimosRESULTADOS = "1"; 
const String IDchannel = "1742489";
String urlread ="http://api.thingspeak.com/channels/"+IDchannel+"/feeds.json?api_key="+APIkeyRead+"&results="+UltimosRESULTADOS;
LiquidCrystal_I2C display(0x27, 16, 2);
Servo servo;
int grauservo=90;
int dado=0;
String valor="3";
String cmanterior;
void setup() {
  servo.attach(15);
  pinMode(4, OUTPUT);
  pinMode(2, INPUT);
  Serial.begin(115200);
  WiFi.begin(ssid, password);
  display.init();
  display.backlight();
  display.setCursor(0,0);
  display.print("conectando-se");
  while (WiFi.status() != WL_CONNECTED) 
  {
    delay(100);
    display.print(".");
  }
  display.clear();
  display.setCursor(0,0);
  display.print("Conectado");
  delay(1000);
  display.setCursor(0,0);
  display.print("Porta: fechada");
}