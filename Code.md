int IRSensor = 2; // connect ir sensor to arduino pin 2
int LED = 12; // conect Led to arduino pin 12

#include <LiquidCrystal.h>

// initialize the library by associating any needed LCD interface pin
// with the arduino pin number it is connected to
const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

int i=0;

int relay_pin = 10;

char key_pressed=0;

const byte rows = 4; 

const byte columns = 4; 

char hexaKeys[rows][columns] = {

{'1','2','3','A'},

{'4','5','6','B'},

{'7','8','9','C'},

{'*','0','#','D'}

};

byte row_pins[rows] = {A0,A1,A2,A3};

byte column_pins[columns] = {A4,A5,3,2};   

Keypad keypad_key = Keypad( makeKeymap(hexaKeys), row_pins, column_pins, rows, columns);
void setup() 
{
  pinMode(relay_pin, OUTPUT);

// set up the LCD's number of columns and rows:
  lcd.begin(16, 2);
  // Print a message to the LCD.
  lcd.print("Group 10 project: Automatic tape dispenser"); //Our topic and group number
  delay(2000);
  pinMode (IRSensor, INPUT); // sensor pin INPUT
  pinMode (LED, OUTPUT); // Led pin OUTPUT
}

void loop()
{
  int statusSensor = digitalRead (IRSensor);
  
  if (statusSensor == 1)
  {
    lcd.setCursor(0, 1);
  //Print a message to second line of LCD
  lcd.print("Input the desired length in cm: ");
    key_pressed = keypad_key.getKey(); //taking input of the length of the tape.
      digitalWrite(relay_pin,HIGH);
      delay(key_pressed*2000);
  }

  }
  //When Tape is not set perfectly.
  else
  {
lcd.setCursor(0, 1);
  //Print a message to second line of LCD
  lcd.print("Error");  }
  
}