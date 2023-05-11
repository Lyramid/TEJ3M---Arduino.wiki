Welcome to the TEJ3M---Arduino wiki!

![](https://cdn.discordapp.com/attachments/516798850443247626/1100055757044580434/IMG_3706.jpg)
````
int red = 10;
int yellow = 9;
int green = 8;
int button = 12;
int buzzer = 3;

void setup(){
  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);
  pinMode(buzzer, OUTPUT); // Set buzzer - pin 9 as an output
  pinMode(button, INPUT);
  digitalWrite(green, HIGH);
  tone(buzzer, 1000);
}

void loop(){
  if (digitalRead(button) == HIGH){
    delay(15); // software debounce
    if (digitalRead(button) == HIGH) {
  // if the switch is HIGH, ie. pushed down - change the lights!
      changeLights();
      //delay(9000); // wait for 15 seconds
    }
  }
/*  
  tone(buzzer, 1000); // Send 1KHz sound signal...
  delay(1000);        // ...for 1 sec
  noTone(buzzer);     // Stop sound...
  delay(1000);        // ...for 1sec
  */
}
void changeLights(){
  // green off, yellow on for 3 seconds
  noTone(buzzer);
  digitalWrite(green, LOW);
  digitalWrite(yellow, HIGH);
  delay(2000);

  // turn off yellow, then turn red on for 5 seconds
  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  delay(3000);

  // red and yellow on for 2 seconds (red is already on though)
  //digitalWrite(yellow, HIGH);
  //delay(2000);

  // turn off red and yellow, then turn on green
  digitalWrite(yellow, LOW);
  digitalWrite(red, LOW);
  digitalWrite(green, HIGH);
  tone(buzzer, 1000);
  delay(4000);
}
````

# April 25, 2023 - Update
![](https://cdn.discordapp.com/attachments/516798850443247626/1100425344206524456/IMG_3707.jpg)
## Code Changes
````
int red = 13;
int yellow = 4;
int green = 8;
int button = 12;
int buzzer = 2;
//int advancedGreen = 7;
int redPin1 = 9;
int greenPin1 = 10;
int bluePin1 = 11;

int redPin2 = 3;
int greenPin2 = 5;
int bluePin2 = 6;

void setup(){
  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);

  pinMode(redPin1, OUTPUT);
  pinMode(greenPin1, OUTPUT);
  pinMode(bluePin1, OUTPUT);

  pinMode(redPin2, OUTPUT);
  pinMode(greenPin2, OUTPUT);
  pinMode(bluePin2, OUTPUT);
  
  pinMode(buzzer, OUTPUT); // Set buzzer - pin 9 as an output
  pinMode(button, INPUT);
  //pinMode(advancedGreen, OUTPUT);
  digitalWrite(green, HIGH);
  //digitalWrite(advancedGreen, HIGH);
  tone(buzzer, 1000);
}

void loop(){
  if (digitalRead(button) == HIGH){
    delay(15); // software debounce
    if (digitalRead(button) == HIGH) {
  // if the switch is HIGH, ie. pushed down - change the lights!
      changeLights();
      //delay(9000); // wait for 15 seconds
    }
  }
/*  
  tone(buzzer, 1000); // Send 1KHz sound signal...
  delay(1000);        // ...for 1 sec
  noTone(buzzer);     // Stop sound...
  delay(1000);        // ...for 1sec
  */
}
//method or function that will set RGB LED 
void setColor(int redValue, int greenValue, int blueValue) {
  analogWrite(redPin1, redValue);
  analogWrite(greenPin1, greenValue);
  analogWrite(bluePin1, blueValue);
}
//method or function for the pedistrian crossing RGB LED
void setCrossing(int redValue, int greenValue, int blueValue) {
  analogWrite(redPin2, redValue);
  analogWrite(greenPin2, greenValue);
  analogWrite(bluePin2, blueValue);
}

void changeLights(){
  // green off, yellow on for 3 seconds
  noTone(buzzer);
  digitalWrite(green, LOW);
  //digitalWrite(advancedGreen, LOW);
  digitalWrite(yellow, HIGH);
  delay(2000);

  // turn off yellow, then turn red on for 5 seconds
  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  delay(3000);

  // red and yellow on for 2 seconds (red is already on though)
  //digitalWrite(yellow, HIGH);
  //delay(2000);

  // turn off red and yellow, then turn on green
  //with advanced green
  digitalWrite(yellow, LOW);
  digitalWrite(red, LOW);
  digitalWrite(green, HIGH);
  //digitalWrite(advancedGreen, HIGH);
  setColor(0, 255, 0); // Green Color
  delay(3000); // waiting for advanced green
  setColor(255, 255, 0); // Yellow Color
  delay(2000); // signaling advanced green is disapearing
  setColor(0, 0, 0); // Yellow Color
  tone(buzzer, 1000);
  delay(4000);
}
````
# April 26, 2023 - Update
![](https://cdn.discordapp.com/attachments/516798850443247626/1100794878188867635/IMG_3710.jpg)
## Code Changes
````
int red = 13;
int yellow = 4;
int green = 8;
int button = 12;
int buzzer = 2;
//int advancedGreen = 7;
int redPin1 = 9;
int greenPin1 = 10;
int bluePin1 = 11;

int redPin2 = 3;
int greenPin2 = 5;
int bluePin2 = 6;

void setup(){
  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);

  pinMode(redPin1, OUTPUT);
  pinMode(greenPin1, OUTPUT);
  pinMode(bluePin1, OUTPUT);

  pinMode(redPin2, OUTPUT);
  pinMode(greenPin2, OUTPUT);
  pinMode(bluePin2, OUTPUT);
  
  pinMode(buzzer, OUTPUT); // Set buzzer - pin 9 as an output
  pinMode(button, INPUT);
  //pinMode(advancedGreen, OUTPUT);
  digitalWrite(green, HIGH);
  //digitalWrite(advancedGreen, HIGH);
  setCrossing(255,0,0); // set crossing to white for go ahead 
}

void loop(){
  if (digitalRead(button) == HIGH){
    delay(15); // software debounce
    if (digitalRead(button) == HIGH) {
  // if the switch is HIGH, ie. pushed down - change the lights!
      changeLights();
      //delay(9000); // wait for 15 seconds
    }
  }
/*  
  tone(buzzer, 1000); // Send 1KHz sound signal...
  delay(1000);        // ...for 1 sec
  noTone(buzzer);     // Stop sound...
  delay(1000);        // ...for 1sec
  */
}
//method or function that will set RGB LED 
void setColor(int redValue, int greenValue, int blueValue) {
  analogWrite(redPin1, redValue);
  analogWrite(greenPin1, greenValue);
  analogWrite(bluePin1, blueValue);
}
//method or function for the pedistrian crossing RGB LED
void setCrossing(int redValue, int greenValue, int blueValue) {
  analogWrite(redPin2, redValue);
  analogWrite(greenPin2, greenValue);
  analogWrite(bluePin2, blueValue);
}

void changeLights(){
  // green off, yellow on for 3 seconds
  noTone(buzzer);
  digitalWrite(green, LOW);
  //digitalWrite(advancedGreen, LOW);
  digitalWrite(yellow, HIGH);
  delay(2000);

  // turn off yellow, then turn red on for 5 seconds
  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  setCrossing(255,255,255); //set crossing to white
  tone(buzzer, 1000);
  delay(3000);

  // red and yellow on for 2 seconds (red is already on though)
  //digitalWrite(yellow, HIGH);
  //delay(2000);

  // turn off red and yellow, then turn on green
  //with advanced green
  digitalWrite(yellow, LOW);
  digitalWrite(red, LOW);
  digitalWrite(green, HIGH);
  //digitalWrite(advancedGreen, HIGH);
  setCrossing(255,0,0); //set crossing to red  
  noTone(buzzer);              
  setColor(0, 255, 0); // Green Color
  delay(3000); // waiting for advanced green
  setColor(255, 255, 0); // Yellow Color
  delay(2000); // signaling advanced green is disapearing
  setColor(0, 0, 0); // advanced green off
  delay(4000);
}
````
# April 28, 2023

![](https://cdn.discordapp.com/attachments/516798850443247626/1101511664270069841/IMG_3711.jpg)
Code for the 7 segment display
## Code Changes
````
#include "SevSeg.h"
SevSeg sevseg; 

void setup(){
  byte numDigits = 4;
  byte digitPins[] = {12, 11, 10, 13};
  byte segmentPins[] = {9, 7, 3, 5, 6, 8, 2, 4};
//{12, 11, 10, 13} OLD PIN ORDER TOP LEFT clockwise
  //{13, 10, 11, 12} TEST PIN ORDER D1 - D4
  bool resistorsOnSegments = false; 
  bool updateWithDelaysIn = true;
  byte hardwareConfig = COMMON_CATHODE; 
  sevseg.begin(hardwareConfig, numDigits, digitPins, segmentPins, resistorsOnSegments);
  sevseg.setBrightness(90);
}

void loop(){
    sevseg.setNumber(10);
    sevseg.refreshDisplay();
    
    /*sevseg.setNumber(9);
    sevseg.refreshDisplay(); 
    
    /*sevseg.setNumber(8);
    sevseg.refreshDisplay(); 
    
    sevseg.setNumber(7);
    sevseg.refreshDisplay(); 
    delay(1000);
    sevseg.setNumber(6);
    sevseg.refreshDisplay(); 
    delay(1000);
    sevseg.setNumber(5);
    sevseg.refreshDisplay(); 
    delay(1000);
    sevseg.setNumber(4);
    sevseg.refreshDisplay(); 
    delay(1000);
    sevseg.setNumber(3);
    sevseg.refreshDisplay(); 
    delay(1000);
    sevseg.setNumber(2);
    sevseg.refreshDisplay(); 
    delay(1000);
    sevseg.setNumber(1);
    sevseg.refreshDisplay(); 
    delay(1000);
    sevseg.setNumber(0);
    sevseg.refreshDisplay(); */     
}
````
# May 1, 2023

![](https://cdn.discordapp.com/attachments/516798850443247626/1102600063093571625/IMG_3715.jpg)
## Code Changes
````
#include "SevSeg.h"
SevSeg sevseg; //Initiate a seven segment controller object
long startNumber = 10; //countdown starts with this number
long endNumber = 0; //countdown ends with this number
float displayTimeSecs = 1; //how long do you want each number on display to show (in secs)
float displayTime = (displayTimeSecs * 5000);

void setup() {
    byte numDigits = 4;  
    byte digitPins[] = {2, 3, 4, 5};
    byte segmentPins[] = {6, 7, 8, 9, 10, 11, 12, 13};
    bool resistorsOnSegments = 0; 
    // variable above indicates that 4 resistors were placed on the digit pins.
    // set variable to 1 if you want to use 8 resistors on the segment pins.
    sevseg.begin(COMMON_CATHODE, numDigits, digitPins, segmentPins, resistorsOnSegments);
    sevseg.setBrightness(90);
}
void loop() {
  
  //tone(buzzerPin,buzzerFrequency,buzzerDuration);
  
  if (startNumber >= endNumber) {
    for (long i = 0; i <= displayTime; i++){
      sevseg.setNumber(startNumber,0);
      sevseg.refreshDisplay();
    } 
  startNumber--;
  //tone(buzzerPin,buzzerFrequency,buzzerDuration);    
  }
  
sevseg.setNumber(8888,0); //after countdown shows endNumber, show this number.
sevseg.refreshDisplay();
}
````
# May 2, 2023

![](https://cdn.discordapp.com/attachments/516798850443247626/1102960764148535386/IMG_3717.jpg)
## Code Changes
````
int red = 13;
int yellow = 4;
int green = 8;
int button = 12;
int buzzer = 2;
//int advancedGreen = 7;
int redPin1 = 9;
int greenPin1 = 10;
int bluePin1 = 11;

int redPin2 = 3;
int greenPin2 = 5;
int bluePin2 = 6;

void setup(){
  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);

  pinMode(redPin1, OUTPUT);
  pinMode(greenPin1, OUTPUT);
  pinMode(bluePin1, OUTPUT);

  pinMode(redPin2, OUTPUT);
  pinMode(greenPin2, OUTPUT);
  pinMode(bluePin2, OUTPUT);
  
  pinMode(buzzer, OUTPUT); // Set buzzer - pin 9 as an output
  pinMode(button, INPUT);
  //pinMode(advancedGreen, OUTPUT);
  digitalWrite(green, HIGH);
  //digitalWrite(advancedGreen, HIGH);
  setCrossing(255,0,0); // set crossing to white for go ahead 
}

void loop(){
  if (digitalRead(button) == HIGH){
    delay(15); // software debounce
    if (digitalRead(button) == HIGH) {
  // if the switch is HIGH, ie. pushed down - change the lights!
      changeLights();
    }
  }
}
//method or function that will set RGB LED 
void setColor(int redValue, int greenValue, int blueValue) {
  analogWrite(redPin1, redValue);
  analogWrite(greenPin1, greenValue);
  analogWrite(bluePin1, blueValue);
}
//method or function for the pedistrian crossing RGB LED
void setCrossing(int redValue, int greenValue, int blueValue) {
  analogWrite(redPin2, redValue);
  analogWrite(greenPin2, greenValue);
  analogWrite(bluePin2, blueValue);
}

void changeLights(){
  // green off, yellow on for 3 seconds
  noTone(buzzer);
  digitalWrite(green, LOW);
  //digitalWrite(advancedGreen, LOW);
  digitalWrite(yellow, HIGH);
  delay(2000);

  // turn off yellow, then turn red on for 5 seconds
  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  setCrossing(255,255,255); //set crossing to white
  tone(buzzer, 1000, 100);
  delay(1000);
  tone(buzzer, 1000, 100);  
  delay(1000);
  tone(buzzer, 1000, 100);
  delay(1000);
  tone(buzzer, 1000, 100);  
  delay(1000);

  // turn off red and yellow, then turn on green
  //with advanced green
  digitalWrite(yellow, LOW);
  digitalWrite(red, LOW);
  setColor(0, 255, 0); // Green Color
  digitalWrite(green, HIGH);
  setCrossing(255,0,0); //set crossing to red  
  noTone(buzzer);              
  setColor(0, 255, 0); // Green Color
  delay(3000); // waiting for advanced green
  setColor(255, 255, 0); // Yellow Color
  delay(2000); // signaling advanced green is disapearing
  setColor(0, 0, 0); // advanced green off
  delay(4000);
}
````
# May 3, 2023

![](https://cdn.discordapp.com/attachments/516798850443247626/1103322367628951642/IMG_3720.jpg)
## Code Changes
````
// include the library code:
#include <LiquidCrystal.h>

// Creates an LCD object. Parameters: (rs, enable, d4, d5, d6, d7)
LiquidCrystal lcd(12, 11, 5, 4, 3, 2);

void setup() 
{
	// set up the LCD's number of columns and rows:
	lcd.begin(16, 2);

	// Clears the LCD screen
	lcd.clear();
}

void loop() 
{
	// Print a message to the LCD.
	lcd.print("    Leo Lao");

	// set the cursor to column 0, line 1
	// (note: line 1 is the second row, since counting begins with 0):
	lcd.setCursor(0, 1);
	// Print a message to the LCD.
	lcd.print(" Daniel Moradi ");
}

````
# May 4, 2023
![IMG_20230504_102109](https://user-images.githubusercontent.com/131680560/236237327-88f2d32c-085d-4197-853e-e4eebc55e747.jpg)
## Code Changes
```` 

// include the library code:
#include <LiquidCrystal.h>

// Creates an LCD object. Parameters: (rs, enable, d4, d5, d6, d7)
LiquidCrystal lcd(3, 5, 6, 10, 11, 9);

byte Hand[8] = {
0b01000,
0b01110,
0b11110,
0b11110,
0b11111,
0b11111,
0b11110,
0b01110,
};

byte Man[8] = {
0b01100,
0b01100,
0b00110,
0b11110,
0b00110,
0b01110,
0b01011,
0b01001,
};

void setup() 
{
	// set up the LCD's number of columns and rows:
	lcd.begin(16, 2);

  // create heart character
	lcd.createChar(0, Hand);
  // create walking character
	lcd.createChar(1, Man);

	// Clears the LCD screen
	lcd.clear();
}

void loop() 
{
	// Print a message to the LCD.
  lcd.setCursor(4, 0);
	lcd.print("Leo Lao");

  lcd.setCursor(1, 0);
	lcd.write(byte(1));
  lcd.write(byte(0));

  lcd.setCursor(12, 0);
  lcd.write(byte(0));
	lcd.write(byte(1));

  // set the cursor to column 0, line 1
	// (note: line 1 is the second row, since counting begins with 0):
	lcd.setCursor(0, 1);
	// Print a message to the LCD.
	lcd.print(" Daniel Moradi ");
}
````
# May 5, 2023

![](https://cdn.discordapp.com/attachments/516798850443247626/1104055125074514030/IMG_3724.jpg)
## Code Changes
````
// include the library code:
#include <LiquidCrystal.h>

// Creates an LCD object. Parameters: (rs, enable, d4, d5, d6, d7)
LiquidCrystal lcd(3, 5, 6, 10, 11, 9);

byte Hand[8] = {
0b00000,
0b01110,
0b11110,
0b11110,
0b11111,
0b11111,
0b11110,
0b01110,
};

byte Man[8] = {
0b01100,
0b01100,
0b00110,
0b11110,
0b00110,
0b01110,
0b01011,
0b01001,
};

int red = 13;
int yellow = 4;
int green = 8;
int button = 12;
int buzzer = 2;

void setup(){
  	// set up the LCD's number of columns and rows:
	lcd.begin(16, 2);

  // create heart character
	lcd.createChar(0, Hand);
  // create walking character
	lcd.createChar(1, Man);

	// Clears the LCD screen
	lcd.clear();

  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);
  
  pinMode(buzzer, OUTPUT); 
  pinMode(button, INPUT);

  //Setting the default state while waiting for the button 
  //to be pressed
  digitalWrite(green, HIGH);
}

void loop(){
  // Print a message to the LCD.
  lcd.setCursor(3, 0);
	lcd.print("Leo Lao");

  lcd.setCursor(0, 0);
	lcd.write(byte(1));
  lcd.write(byte(0));

  lcd.setCursor(11, 0);
  lcd.write(byte(0));
	lcd.write(byte(1));

  // set the cursor to column 0, line 1
	// (note: line 1 is the second row, since counting begins with 0):
	lcd.setCursor(0, 1);
	// Print a message to the LCD.
	lcd.print("Daniel Moradi ");
  if (digitalRead(button) == HIGH){
    delay(15); // software debounce
    if (digitalRead(button) == HIGH) {
  // if the switch is HIGH, ie. pushed down - change the lights!
      changeLights();
    }
  }
}


void changeLights(){
  // green off, yellow on for 3 seconds
  noTone(buzzer);
  digitalWrite(green, LOW);
  //digitalWrite(advancedGreen, LOW);
  digitalWrite(yellow, HIGH);
  delay(2000);

  // turn off yellow, then turn red on for 5 seconds
  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  lcd.clear();
  lcd.setCursor(15, 0);
	lcd.write(byte(1));
  //setCrossing(255,255,255); //set crossing to white
  tone(buzzer, 1000, 100);
  lcd.setCursor(15, 1);
	lcd.print("4");
  delay(1000);
  tone(buzzer, 1000, 100);
  lcd.setCursor(15, 1);
	lcd.print("3");  
  delay(1000);
  tone(buzzer, 1000, 100);
  lcd.setCursor(15, 1);
	lcd.print("2"); 
  delay(1000);
  tone(buzzer, 1000, 100);
  lcd.setCursor(15, 1);
	lcd.print("1");   
  delay(1000);
  lcd.setCursor(15, 1);
	lcd.print("0");
  lcd.setCursor(15, 1);
  lcd.print(" ");  
  lcd.setCursor(15, 0);
	lcd.write(byte(0));
  delay(500);


  // turn off red and yellow, then turn on green
  //with advanced green
  digitalWrite(yellow, LOW);
  digitalWrite(red, LOW);
  lcd.setCursor(12, 0);//Advanced grteen
  lcd.print("<-");
  digitalWrite(green, HIGH);
  noTone(buzzer);              
  delay(3000); // waiting for advanced green
  //setColor(255, 255, 0); // Yellow Color
  delay(2000); // signaling advanced green is disapearing
  lcd.setCursor(12, 0);//Advanced grteen
  lcd.print("  ");
}
````
## Integration (Unfinished)

![](https://cdn.discordapp.com/attachments/516798850443247626/1104054965154091048/IMG_3722.jpg)

````
// include the library code:
#include <LiquidCrystal.h>

// Creates an LCD object. Parameters: (rs, enable, d4, d5, d6, d7)
LiquidCrystal lcd(3, 5, 6, 10, 11, 9);

byte Hand[8] = {
0b00000,
0b01110,
0b11110,
0b11110,
0b11111,
0b11111,
0b11110,
0b01110,
};

byte Man[8] = {
0b01100,
0b01100,
0b00110,
0b11110,
0b00110,
0b01110,
0b01011,
0b01001,
};

int red = 13;
int yellow = 4;
int green = 8;
int button = 12;
int buzzer = 2;

void setup(){
  // set up the LCD's number of columns and rows:
	lcd.begin(16, 2);

  // create heart character
	lcd.createChar(0, Hand);
  // create walking character
	lcd.createChar(1, Man);

	// Clears the LCD screen
	lcd.clear();

  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);
  
  pinMode(buzzer, OUTPUT); 
  pinMode(button, INPUT);
}

void loop(){
  int count = 0;
  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  //lcd.setCursor(12, 0);//Advanced green
	//lcd.print("<-");
  //digitalWrite(green, HIGH);
  noTone(buzzer);              
  delay(11000); // waiting for advanced green
  lcd.setCursor(12, 0);
	lcd.print("  ");

  while(count<=1500){
    for(int i=15; i>=0;i--){
    if(i>=10){
      lcd.setCursor(14, 1);
    }
    else{
      lcd.setCursor(14, 1);
      lcd.print(" ");      
      lcd.setCursor(15, 1);
    }
	  lcd.print(i);
    delay(1000);
    tone(buzzer, 1000, 100);
    delay(10);
    count++;
  }
  }
changeLights();  
}


void changeLights(){
  // green off, yellow on for 3 seconds
  noTone(buzzer);
  digitalWrite(green, LOW);
  //digitalWrite(advancedGreen, LOW);
  digitalWrite(yellow, HIGH);
  delay(5000);

  // turn off yellow, then turn red on for 5 seconds
  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  lcd.clear();
  lcd.setCursor(15, 0);
	lcd.write(byte(1));
  //setCrossing(255,255,255); //set crossing to white
  tone(buzzer, 1000, 100);

  for(int i=15; i>=0;i--){
    if(i>=10){
      lcd.setCursor(14, 1);
    }
    else{
      lcd.setCursor(14, 1);
      lcd.print(" ");      
      lcd.setCursor(15, 1);

    }
	  lcd.print(i);
    delay(1000);
    tone(buzzer, 1000, 100);
  }
  
  


  // turn off red and yellow, then turn on green
  //with advanced green
  digitalWrite(yellow, LOW);
  digitalWrite(red, LOW);
  lcd.setCursor(12, 0);//Advanced grteen
	lcd.print("<-");
  digitalWrite(green, HIGH);
  noTone(buzzer);              
  delay(3000); // waiting for advanced green
  //setColor(255, 255, 0); // Yellow Color
  delay(2000); // signaling advanced green is disapearing
  lcd.setCursor(12, 0);//Advanced grteen
	lcd.print("  ");
}
````
# May 8, 2023

![](https://cdn.discordapp.com/attachments/516798850443247626/1105124853691990056/IMG_3729.jpg)
## Current Code
````
// include the library code:
#include <LiquidCrystal.h>

// Creates an LCD object. Parameters: (rs, enable, d4, d5, d6, d7)
LiquidCrystal lcd(3, 5, 6, 10, 11, 9);

byte Hand[8] = {
0b00000,
0b01110,
0b11110,
0b11110,
0b11111,
0b11111,
0b11110,
0b01110,
};

byte Man[8] = {
0b01100,
0b01100,
0b00110,
0b11110,
0b00110,
0b01110,
0b01011,
0b01001,
};

int red = 13;
int yellow = 4;
int green = 8;
int button = 12;
int buzzer = 2;

void setup(){
  //set up the LCD's number of columns and rows
  lcd.begin(16, 2);

  //Create Hand character
  lcd.createChar(0, Hand);
  //Create Walking character
  lcd.createChar(1, Man);

  //Clears the LCD screen
  lcd.clear();

  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);
  
  pinMode(buzzer, OUTPUT); 
  pinMode(button, INPUT);
}

void loop(){
  digitalWrite(green,LOW); //Setting default states of the LEDs during the beginning
  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  noTone(buzzer);         //Default no buzzer
  lcd.setCursor(15, 0);
  lcd.write(byte(0));     //Default no crossing while         
  delay(11000); // waiting for their advanced green
  lcd.setCursor(12, 0);
  lcd.print("  ");
  lcd.setCursor(15, 0);
  lcd.write(byte(1));   //Setting crossing to the man

//Run the crossing screen for 20 seconds while they run green light (15sec) and the yellow light (5sec)  
//Should be ~20 sec delay total
  for(int i=20; i>=0;i--){
    if(i>=10){
      lcd.setCursor(14, 1);
    }
    else{
      lcd.setCursor(14, 1);
      lcd.print(" ");      
      lcd.setCursor(15, 1);
    }
    lcd.print(i);
    delay(1000);
    tone(buzzer, 600, 100);
  }

  noTone(buzzer); 
  lcd.setCursor(15, 0); //Swapping to the hand after crossing is done
  lcd.write(byte(0));
  lcd.setCursor(14, 1); //Clearing the countdown
  lcd.print("  ");  

  //Running the change lights after the crossing is done
  changeLights();  
}


void changeLights(){
  //Advance Green with RED crossing (11000 delay)
  digitalWrite(yellow, LOW);
  digitalWrite(red, LOW);
  lcd.setCursor(12, 0);//Advanced grteen
  lcd.print("<-");
  digitalWrite(green, HIGH);             
  delay(11000); // waiting for advanced green
  lcd.setCursor(12, 0);//turning off advanced green with green light still on
  lcd.print("  ");

  //Regular Green with RED crossing (15 count variable timing)
  for(int crosscount =0; crosscount <16; crosscount++){
      tone(buzzer, 0, 10);   //USING THEIR loop to keep same timings but
      delay(1000);                //none of the function
    }
}
````