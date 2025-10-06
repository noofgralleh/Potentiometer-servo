# Potentiometer-servo
#include <Servo.h>

Servo myServo;           // إنشاء كائن للسيرفو
const int potPin = A0;   // البوتنشيوميتر
int potValue;            // القراءة من البوتنشيوميتر
int angle;               // الزاوية المحسوبة للسيرفو

void setup() {
  myServo.attach(9);     // توصيل السيرفو إلى المنفذ 9
  Serial.begin(9600);
}

void loop() {
  potValue = analogRead(potPin);      // قراءة من البوتنشيوميتر (0 - 1023)
  angle = map(potValue, 0, 1023, 0, 180);  // تحويل القيمة إلى زاوية (0° - 180°)
  
  myServo.write(angle);   // تحريك السيرفو إلى الزاوية
  Serial.print("Pot: ");
  Serial.print(potValue);
  Serial.print("  ->  Angle: ");
  Serial.println(angle);

  delay(15);  // تأخير بسيط لتنعيم الحركة
}
