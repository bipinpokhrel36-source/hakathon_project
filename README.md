# hakathon_project
group project
define trigPin 2
#define echoPin 3
#define buzzer 6
#define ledPin 13
#define slidePin 7

const int detectionRange = 16; // Detection range in cm
unsigned long previousMillis = 0;
int sirenState = 0;             // 0 = low tone, 1 = high tone
const long interval = 150;      // Siren change interval in ms

void setup() 
{
  Serial.begin(9600); 
  pinMode(trigPin, OUTPUT); 
  pinMode(echoPin, INPUT);
  pinMode(buzzer, OUTPUT);
  pinMode(ledPin, OUTPUT);
  pinMode(slidePin, INPUT_PULLUP); // slide switch
}

void loop() 
{
  long duration;
  int distance;

  // Read slide switch
  int switchState = digitalRead(slidePin);

  // Ultrasonic pulse
  digitalWrite(trigPin, LOW);        
  delayMicroseconds(2);              
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);           
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH, 30000);
  distance = (duration / 2) / 29.1;

  Serial.print("Distance: ");
  Serial.print(distance);
  Serial.println(" cm");

  // If switch is OFF (LOW) → disable alarm
  if (switchState == LOW)
  {
    digitalWrite(ledPin, LOW);
    noTone(buzzer);
  }
  else
  {
    // Activate alarm if object is within detection range
    if (distance > 0 && distance <= detectionRange)
    {
      digitalWrite(ledPin, HIGH);

      // Non-blocking siren
      unsigned long currentMillis = millis();
      if (currentMillis - previousMillis >= interval)
      {
        previousMillis = currentMillis;

        if (sirenState == 0)
        {
          tone(buzzer, 1000); // low note
          sirenState = 1;
        }
        else
        {
          tone(buzzer, 1500); // high note
          sirenState = 0;
        }
      }
    }
    else
    {
      digitalWrite(ledPin, LOW);
      noTone(buzzer);
    }
  }
}
