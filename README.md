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

CODE:
#include <Wire.h>
#include <RTClib.h>
#include <string.h>
#include <stdio.h>

RTC_DS1307 rtc;

// LDR sensor
const int LDR_PIN = A0;
const int DARK_THRESHOLD = 500;

// 4 PIR sensors
const int pirPins[] = {2, 3, 4, 5};

// 4 LEDs
const int ledPins[] = {8, 9, 10, 11};

const int NUM_ZONES = 4;

// LED turns OFF 15 seconds after the last detected motion
const unsigned long HOLD_TIME = 15000UL;

unsigned long lastMotionTime[NUM_ZONES] = {0};
bool zoneActive[NUM_ZONES] = {false};

char commandBuffer[40];
byte commandIndex = 0;


// Control an individual LED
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


// Display RTC time
void printTime() {
  DateTime now = rtc.now();

  char timeText[24];

  snprintf(timeText, sizeof(timeText),
           "%04d-%02d-%02d %02d:%02d:%02d",
           now.year(), now.month(), now.day(),
           now.hour(), now.minute(), now.second());

  Serial.print("RTC time: ");
  Serial.println(timeText);
}


// Process Serial Monitor commands
void processCommand(char *cmd) {
  if (strcmp(cmd, "TIME") == 0) {
    printTime();
    return;
  }

  if (strcmp(cmd, "HELP") == 0) {
    Serial.println("SET YYYY-MM-DD HH:MM:SS");
    Serial.println("TIME");
    Serial.println("HELP");
    return;
  }

  int y, mo, d, h, mi, s;

  if (sscanf(cmd, "SET %d-%d-%d %d:%d:%d",
             &y, &mo, &d, &h, &mi, &s) == 6) {

    if (y < 2000 || y > 2099 ||
        mo < 1 || mo > 12 ||
        d < 1 || d > 31 ||
        h < 0 || h > 23 ||
        mi < 0 || mi > 59 ||
        s < 0 || s > 59) {
      Serial.println("Invalid date/time.");
      return;
    }

    rtc.adjust(DateTime(y, mo, d, h, mi, s));

    Serial.println("RTC time updated!");
    printTime();
    return;
  }

  Serial.println("Unknown command. Type HELP.");
}


// Read commands from Serial Monitor
void readSerialCommands() {
  while (Serial.available() > 0) {
    char c = Serial.read();

    if (c == '\n' || c == '\r') {
      if (commandIndex > 0) {
        commandBuffer[commandIndex] = '\0';
        processCommand(commandBuffer);
        commandIndex = 0;
      }
    }
    else if (commandIndex < sizeof(commandBuffer) - 1) {
      commandBuffer[commandIndex++] = c;
    }
    else {
      commandIndex = 0;
      Serial.println("Command too long.");
    }
  }
}


void setup() {
  Serial.begin(9600);
  Wire.begin();

  // Initialize RTC
  if (!rtc.begin()) {
    Serial.println("RTC not found! Check SDA/SCL.");
    while (true) {}
  }

  // Set RTC to compilation time only if it has stopped
  if (!rtc.isrunning()) {
    rtc.adjust(DateTime(F(__DATE__), F(__TIME__)));
  }

  pinMode(LDR_PIN, INPUT);

  // Initialize sensors and LEDs
  for (int i = 0; i < NUM_ZONES; i++) {
    pinMode(pirPins[i], INPUT);
    pinMode(ledPins[i], OUTPUT);
  }

  allLightsOff();

  Serial.println();
  Serial.println("4-Zone Smart Street Light Ready!");
  Serial.println("Type HELP for RTC commands.");
  Serial.println("Allow PIR sensors to stabilize.");

  printTime();
}


void loop() {
  readSerialCommands();

  DateTime now = rtc.now();

  int hourNow = now.hour();
  int minuteNow = now.minute();

  // Schedule: 6 PM to 6 AM
  bool scheduledTime = (hourNow >= 18 || hourNow < 6);

  // Read LDR
  int lightValue = analogRead(LDR_PIN);

  // Assumes higher LDR reading means darkness
  bool isNight = (lightValue > DARK_THRESHOLD);

  // Street lights operate only during scheduled nighttime
  if (!scheduledTime || !isNight) {
    allLightsOff();
  }
  else {
    // Control each zone independently
    for (int i = 0; i < NUM_ZONES; i++) {

      bool motion = (digitalRead(pirPins[i]) == HIGH);

      if (motion) {
        // Record latest motion time and turn LED ON
        lastMotionTime[i] = millis();
        setZoneLight(i, true);
      }
      else {
        // If no motion for 15 seconds, turn LED OFF
        if (zoneActive[i] &&
            millis() - lastMotionTime[i] >= HOLD_TIME) {
          setZoneLight(i, false);
        }
      }
    }
  }

  // Debug information every second
  static unsigned long lastPrint = 0;

  if (millis() - lastPrint >= 1000UL) {
    lastPrint = millis();

    Serial.print("Time: ");

    if (hourNow < 10) Serial.print('0');
    Serial.print(hourNow);
    Serial.print(':');

    if (minuteNow < 10) Serial.print('0');
    Serial.print(minuteNow);

    Serial.print(" | Schedule: ");
    Serial.print(scheduledTime ? "ON" : "OFF");

    Serial.print(" | LDR: ");
    Serial.print(lightValue);

    Serial.print(" | PIR: ");

    for (int i = 0; i < NUM_ZONES; i++) {
      Serial.print(digitalRead(pirPins[i]));
      Serial.print(' ');
    }

    Serial.print("| LEDs: ");

    for (int i = 0; i < NUM_ZONES; i++) {
      Serial.print(zoneActive[i] ? "ON " : "OFF ");
    }

    Serial.println();
  }

  delay(20);
}

