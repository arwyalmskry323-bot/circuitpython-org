#include <Wire.h>
#include <LiquidCrystal_I2C.h>
 
// LCD
LiquidCrystal_I2C lcd(0x27, 16, 2);
 
// ESP32 Pins
const int TRIG = 5;
const int ECHO = 18;
const int RAIN_D0 = 34;
const int RAIN_A0 = 33;
const int PH_PIN = 4;
const int BUZZER = 19;
 
// Water level threshold
const float MAX_DISTANCE = 20.0;
 
float distance;
int rainDigital;
int rainAnalog;
int phRaw;
float phVoltage;
 
void setup() {
 
  Serial.begin(115200);
 
  // LCD
  Wire.begin(21, 22);
  lcd.init();
  lcd.backlight();
 
  // Ultrasonic
  pinMode(TRIG, OUTPUT);
  pinMode(ECHO, INPUT);
 
  // Rain sensor
  pinMode(RAIN_D0, INPUT);
 
  // pH sensor
  pinMode(PH_PIN, INPUT);
 
  // Buzzer
  pinMode(BUZZER, OUTPUT);
  digitalWrite(BUZZER, LOW);
 
  lcd.setCursor(0, 0);
  lcd.print("Water Monitoring");
 
  lcd.setCursor(0, 1);
  lcd.print("System Starting");
 
  delay(2000);
  lcd.clear();
}
 
void loop() {
 
  // 1. Ultrasonic Sensor
  digitalWrite(TRIG, LOW);
  delayMicroseconds(2);
 
  digitalWrite(TRIG, HIGH);
  delayMicroseconds(10);
 
  digitalWrite(TRIG, LOW);
 
  long duration = pulseIn(ECHO, HIGH, 30000);
 
  if (duration > 0) {
    distance = duration * 0.0343 / 2;
  } else {
    distance = -1;
  }
 
  // 2. Rain Sensor
  rainDigital = digitalRead(RAIN_D0);
  rainAnalog = analogRead(RAIN_A0);
 
  // 3. pH Sensor
  phRaw = analogRead(PH_PIN);
  phVoltage = phRaw * 3.3 / 4095.0;
 
  // Rain detection
  // LOW usually means rain detected
  bool rainDetected = (rainDigital == LOW);
 
  // Water level warning
  bool lowWater =
    (distance > MAX_DISTANCE || distance < 0);
 
  // 4. Buzzer Alarm
  if (rainDetected || lowWater) {
    digitalWrite(BUZZER, HIGH);
  } else {
    digitalWrite(BUZZER, LOW);
  }
 
  // 5. LCD Display
  lcd.clear();
 
  lcd.setCursor(0, 0);
 
  if (distance >= 0) {
    lcd.print("Distance:");
    lcd.print(distance, 1);
    lcd.print("cm");
  } else {
    lcd.print("Distance: Error");
  }
 
  lcd.setCursor(0, 1);
 
  if (rainDetected) {
    lcd.print("Rain: DETECTED");
  } else {
    lcd.print("Rain: NOT FOUND");
  }
 
  // 6. Serial Monitor
  Serial.println("==================");
 
  Serial.print("Water Distance: ");
  Serial.print(distance);
  Serial.println(" cm");
 
  Serial.print("Rain Digital: ");
  Serial.println(rainDigital);
 
  Serial.print("Rain Analog: ");
  Serial.println(rainAnalog);
 
  Serial.print("pH Raw Value: ");
  Serial.println(phRaw);
 
  Serial.print("pH Voltage: ");
  Serial.print(phVoltage);
  Serial.println(" V");
 
  Serial.print("Rain Status: ");
  Serial.println(rainDetected ? "DETECTED" : "NOT DETECTED");
 
  Serial.print("Water Status: ");
  Serial.println(lowWater ? "LOW / ERROR" : "NORMAL");
 
  delay(1000);
}
