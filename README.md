#include <Wire.h>
#include <LiquidCrystal_I2C.h>

LiquidCrystal_I2C lcd(0x27, 16, 2);


#define SOIL_PIN A2
#define PUMP 8


#define LED_LOW 5
#define LED_MID 6
#define LED_HIGH 7

int soil;
int moisture;

void setup()
{
  pinMode(PUMP, OUTPUT);

  pinMode(LED_LOW, OUTPUT);
  pinMode(LED_MID, OUTPUT);
  pinMode(LED_HIGH, OUTPUT);

  Serial.begin(9600);

  lcd.init();
  lcd.backlight();

  lcd.setCursor(0, 0);
  lcd.print("Smart Irrigation");
}

void loop()
{
  soil = analogRead(SOIL_PIN);
  moisture = map(soil, 0, 1023, 100, 0);

  //Serial.print("Moisture: ");
  Serial.println(moisture);

  
  lcd.setCursor(0, 1);
  lcd.print("                ");

  lcd.setCursor(0, 1);
  lcd.print("M:");
  lcd.print(moisture);
  lcd.print("% ");

  // Logic
  if (moisture < 6)
  {
    digitalWrite(PUMP, HIGH); // OFF

    digitalWrite(LED_LOW, HIGH); // Red
    digitalWrite(LED_MID, LOW);
    digitalWrite(LED_HIGH, LOW);

    lcd.setCursor(8, 1);
    lcd.print("Dry");
  }
  else if (moisture >= 7 && moisture <= 50)
  {
    digitalWrite(PUMP, LOW); //ON

    digitalWrite(LED_LOW, LOW);
    digitalWrite(LED_MID, HIGH); //GREEN
    digitalWrite(LED_HIGH, LOW);

    lcd.setCursor(8, 1);
    lcd.print("Pump ON ");
  }
  else 
  {
    digitalWrite(PUMP, HIGH); // OFF

    digitalWrite(LED_LOW, LOW);
    digitalWrite(LED_MID, LOW);
    digitalWrite(LED_HIGH, HIGH); //WHITE

    lcd.setCursor(8, 1);
    lcd.print("Wet OFF ");
  }

  delay(500);
}
