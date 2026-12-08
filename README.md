Intelligent Solar Lighting and Energy Management System

Project Description

An Intelligent Solar Lighting and Energy Management System uses solar energy, LDR and PIR sensors, and an Arduino to automate street lighting. It adjusts LED brightness based on surrounding light and detects movement to optimize energy consumption, reduce electricity costs, and promote sustainable and efficient energy management.

Components Used

- Arduino
- LDR Sensor
- PIR Sensors
- LEDs
- RTC Module

Objectives

- Automate street lighting.
- Reduce unnecessary energy consumption.
- Improve energy efficiency.
- Promote renewable energy usage.

Working Principle

The LDR sensor detects surrounding light conditions, while PIR sensors detect movement. Arduino processes the sensor inputs and controls the LEDs accordingly.
Code :
// 4-Zone Automatic Smart Street Light
// Without RTC and Manual Switch

// LDR Sensor
const int LDR_PIN = A0;
const int DARK_THRESHOLD = 60;

// PIR Sensors
const int pirPins[] = {2, 3, 4, 5};

// LEDs
const int ledPins[] = {8, 9, 10, 11};

const int NUM_ZONES = 4;

// LED OFF delay after motion stops
const unsigned long HOLD_TIME = 15000UL;

// Motion tracking
unsigned long lastMotionTime[NUM_ZONES] = {0};
bool zoneActive[NUM_ZONES] = {false};


// Control individual LED
void setZoneLight(int zone, bool on) {
  digitalWrite(ledPins[zone], on ? HIGH : LOW);
  zoneActive[zone] = on;
}


// Turn all LEDs OFF
void allLightsOff() {
  for (int i = 0; i < NUM_ZONES; i++) {
    setZoneLight(i, false);
    lastMotionTime[i] = 0;
  }
}


void setup() {

  Serial.begin(9600);

  // Initialize LDR
  pinMode(LDR_PIN, INPUT);

  // Initialize PIR sensors and LEDs
  for (int i = 0; i < NUM_ZONES; i++) {
    pinMode(pirPins[i], INPUT);
    pinMode(ledPins[i], OUTPUT);
  }

  allLightsOff();

  Serial.println();
  Serial.println("Automatic Smart Street Light Ready!");
  Serial.println("RTC and Manual Switch Not Required.");
  Serial.println("Allow PIR sensors to stabilize.");
}


void loop() {

  // Read LDR value
  int lightValue = analogRead(LDR_PIN);

  // Higher reading means darkness
  bool isNight = (lightValue > DARK_THRESHOLD);

  // Daytime: Turn all LEDs OFF
  if (!isNight) {

    allLightsOff();

  }

  // Nighttime: Activate PIR-based lighting
  else {

    for (int i = 0; i < NUM_ZONES; i++) {

      bool motion =
        (digitalRead(pirPins[i]) == HIGH);

      if (motion) {

        // Record latest motion
        lastMotionTime[i] = millis();

        // Turn corresponding LED ON
        setZoneLight(i, true);

      }

      else {

        // Turn LED OFF after 15 seconds
        // without motion
        if (zoneActive[i] &&
            millis() - lastMotionTime[i] >= HOLD_TIME) {

          setZoneLight(i, false);

        }
      }
    }
  }


  // Serial monitoring every second
  static unsigned long lastPrint = 0;

  if (millis() - lastPrint >= 1000UL) {

    lastPrint = millis();

    Serial.print("LDR: ");
    Serial.print(lightValue);

    Serial.print(" | Environment: ");
    Serial.print(isNight ? "DARK" : "BRIGHT");

    Serial.print(" | PIR: ");

    for (int i = 0; i < NUM_ZONES; i++) {
      Serial.print(digitalRead(pirPins[i]));
      Serial.print(" ");
    }

    Serial.print("| LEDs: ");

    for (int i = 0; i < NUM_ZONES; i++) {
      Serial.print(zoneActive[i] ? "ON " : "OFF ");
    }

    Serial.println();
  }

  delay(20);
}
