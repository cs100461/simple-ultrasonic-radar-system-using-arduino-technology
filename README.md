# simple-ultrasonic-radar-system-using-arduino-technology
#include <SPI.h>
#include <Wire.h> 
#include <LiquidCrystal_I2C.h>
#include <Servo.h> 
#include "Ucglib.h"

const int Buzzer = 2;
const int trigPin = 6;
const int echoPin = 5;
int sound = 500;
int Ymax = 128;
int Xmax = 160;
int base = 8;
int pos = base+6;
int deg=0;
int x;
int val =200;
int j = 2;
Servo myServo; 
LiquidCrystal_I2C lcd(0x27, 2, 1, 0, 4, 5, 6, 7, 3, POSITIVE);

long duration;
int distance;
int k;

Ucglib_ST7735_18x128x160_SWSPI ucg(/*sclk=*/ 13, /*data=*/ 11, /*cd=*/ 9, /*cs=*/ 10, /*reset=*/ 8);

void setup(void)
{
  delay(1000);
  myServo.write(80);
  lcd.begin(16,2); // Initialiser l'interface de Lcd avec leurs Dimensions
  lcd.backlight();
  
  ucg.begin(UCG_FONT_MODE_SOLID);
  ucg.setFont(ucg_font_6x10_tr);
  ucg.clearScreen();
  ucg.setRotate270();
   
  pinMode(trigPin, OUTPUT); // Sets the trigPin as an Output
  pinMode(echoPin, INPUT); // Sets the echoPin as an Input
  //pinMode(buzzer, OUTPUT); // sets the buzzers as an output
  Serial.begin(9600);
  myServo.attach(3); // Defines on which pin is the servo motor attached

}


void loop(void)
{
  
 fix(); 

   for ( x=80; x >= 10; x--){  
     distance = calculateDistance();
     Serial.println(distance); 
     k = map(x, 80, 10, 15,165); 
     myServo.write(k);
     
  //controlling buzzer
  if(distance > 300)
  {
    noTone(Buzzer); //buzzer off
  }
  else
  {
    tone(Buzzer,40); //buzzeer on
  }
  if (distance < 300){
    int f = x+6;
    ucg.setColor(255, 0, 0); //color when object is detected
    ucg.drawLine(Xmax/2, pos, -val*cos(radians(f*2)),val*sin(radians(f*2)));
    lcd.setCursor(0,0);
    lcd.print("OBJECT AT: ");
    lcd.print(distance); 
    lcd.print("cm  "); 
    delay(10);
    lcd.setCursor(0,1);
    lcd.print("Angle : ");
    lcd.print(deg);
    lcd.print((char)223);
    lcd.print("  ");
    delay(2000);
  }
  else{
    lcd.setCursor(0,0);
    lcd.print("NOTHING IN RANGE");
    delay(10);
    lcd.setCursor(0,1);
    lcd.print("Angle : ");
    lcd.print(deg);
    lcd.print((char)223);
    lcd.print("  ");
    delay(80);
  }
  ucg.setColor(0, 207, 0);
  ucg.drawLine(Xmax/2, pos, -200*cos(radians(x*2)),200*sin(radians(x*2)));

  int d = x+1;
  ucg.setColor(0, 207, 0);

  int c = x+2;
  ucg.setColor(0, 207, 0);

  int b = x+3;
  ucg.setColor(0, 102, 0);

  int a = x+4;
  ucg.setColor(0, 102, 0);
 
  int e = x+5;
  ucg.setColor(0, 0, 0);
//background color
  ucg.drawLine(Xmax/2, pos, -200*cos(radians(e*2)),200*sin(radians(e*2)));
  ucg.setColor(220, 220, 220); //color of horizontal labels
  ucg.setPrintPos(160,0);
  ucg.setPrintDir(2);
  ucg.print("Deg :"); 
  deg = map (x, 80, 10 , 0, 180); 
  ucg.setPrintPos(120,0);
  ucg.setPrintDir(2);
  ucg.print(deg);
  ucg.setPrintPos(10,0);
  ucg.print(distance);
   
  ucg.setColor(220, 220, 220); //colors of vertical axis (RED)
  ucg.setPrintPos(90,38);
  ucg.setPrintDir(2);
  ucg.print("100");
  ucg.setPrintPos(90,70);
  ucg.print("200");
  ucg.setPrintPos(90,110);
  ucg.print("300");
  }
   
  fix();
   
  for ( x=10; x <= 80; x++){  
    distance =
calculateDistance();
    Serial.println(distance); 
    k = map(x, 10, 80, 165,15); 
    myServo.write(k);
   if(distance > 300)
  {
    noTone(Buzzer); //buzzer off
  }
  else
  {
    tone(Buzzer,40); //buzzeer on
  }
  if (distance < 300){
    int e = x-5;
    ucg.setColor(255 , 0, 0);//color when object is detected
    ucg.drawLine(Xmax/2, pos, -val*cos(radians(e*2)),val*sin(radians(e*2)));
    lcd.setCursor(0,0);
    lcd.print("OBJECT AT: ");
    lcd.print(distance); 
    lcd.print("cm  "); 
    delay(10);
    lcd.setCursor(0,1);
    lcd.print("Angle : ");
    lcd.print(deg);
    lcd.print((char)223);
    lcd.print("  ");
    delay(80);
  }
  else{
    lcd.setCursor(0,0);
    lcd.print("NOTHING IN RANGE");
    delay(10);
lcd.setCursor(0,1);
    lcd.print("Angle: ");
    lcd.print(deg);
    lcd.print((char)223);
    lcd.print("  ");
    delay(80);
  }
  
  ucg.setColor(0, 207, 0);
  ucg.drawLine(Xmax/2, pos, -200*cos(radians(x*2)),200*sin(radians(x*2)));

   int a = x-1;
   
   int b = x-2;
   ucg.setColor(0, 102, 0);
  
   int c = x-3;
   ucg.setColor(0, 102, 0);
   
   int d = x-4;
  ucg.setColor(0, 0, 0); //background color
  ucg.drawLine(Xmax/2, pos, -200*cos(radians(d*2)),200*sin(radians(d*2)));
  ucg.setColor(220, 220, 220);// color or horizontal labels
  ucg.setPrintPos(160,0);
  ucg.setPrintDir(2);
  ucg.print("Deg :"); 
  deg = map (x, 10, 80 , 0, 180); 
 ucg.setPrintPos(120,0);
  ucg.setPrintDir(2);
  ucg.print(deg); 
  ucg.setPrintPos(10,0);
  ucg.print(distance); 
  
  ucg.setColor(220, 220, 220); //color of vertical axis labels
  ucg.setPrintPos(90,38);
  ucg.setPrintDir(2);
  ucg.print("100");
  ucg.setPrintPos(90,70);
  ucg.print("200");
  ucg.setPrintPos(90,110);
  ucg.print("300");

  }
     
}

void fix(){
  ucg.setColor(255, 0, 0);
  ucg.drawDisc(Xmax/2, base, 5, UCG_DRAW_LOWER_RIGHT);
  ucg.drawDisc(Xmax/2, base, 5, UCG_DRAW_LOWER_LEFT);
  
  ucg.setColor(225, 255, 50);// (YELLOW)
  ucg.drawCircle(80, base, 115,
UCG_DRAW_LOWER_RIGHT);
  ucg.drawCircle(80, base, 115, UCG_DRAW_LOWER_LEFT);  
    
  ucg.drawCircle(80, base, 78, UCG_DRAW_LOWER_RIGHT);
  ucg.drawCircle(80, base, 78, UCG_DRAW_LOWER_LEFT);
  
  ucg.drawCircle(80, base, 40, UCG_DRAW_LOWER_RIGHT);
  ucg.drawCircle(80, base, 40, UCG_DRAW_LOWER_LEFT);
  
  ucg.drawLine(0, base, 160,base);
  
  ucg.setColor(0, 0, 0);
  ucg.drawBox(100, 0, 30, 8); 
}


int calculateDistance(){ 
  digitalWrite(trigPin, LOW); 
 delayMicroseconds(2);
  // Sets the trigPin on HIGH state for 10 micro seconds
  digitalWrite(trigPin, HIGH); 
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);
  duration = pulseIn(echoPin, HIGH); // Reads the echoPin, returns the sound wave travel time in microseconds
  distance= duration*0.034/2;
  return distance;
}
