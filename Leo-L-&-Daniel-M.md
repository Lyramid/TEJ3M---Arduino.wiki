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

