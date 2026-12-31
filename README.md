# smart-inverter-backup-monitoring-system
The Smart Inverter Backup Monitoring System is an electronic project that monitors inverter battery voltage and backup status using an Arduino and voltage sensor. It displays battery information on an LCD screen and provides a buzzer alert when the battery voltage becomes low.
#include <LiquidCrystal.h>

LiquidCrystal lcd(12, 11, 5, 4, 3, 2);

int sensorPin = A0;
int buzzer = 8;

float voltage = 0;

void setup() {
  lcd.begin(16, 2);
  pinMode(buzzer, OUTPUT);

  lcd.print("Smart Inverter");
  lcd.setCursor(0, 1);
  lcd.print("Monitoring");
  delay(2000);
  lcd.clear();
}

void loop() {
  int sensorValue = analogRead(sensorPin);

  // Example calibration for a 5:1 voltage divider
  voltage = sensorValue * (5.0 / 1023.0) * 5.0;

  lcd.setCursor(0, 0);
  lcd.print("Battery Voltage");

  lcd.setCursor(0, 1);
  lcd.print(voltage);
  lcd.print(" V     ");

  if (voltage < 11.0) {
    digitalWrite(buzzer, HIGH);
  } else {
    digitalWrite(buzzer, LOW);
  }

  delay(1000);
}
