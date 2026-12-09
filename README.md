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
/*
  =========================================================
       4-ZONE AUTOMATIC SMART STREET LIGHT SYSTEM
  =========================================================

  Features:
  1. LDR automatically detects day and night.
  2. During daytime, all LEDs remain OFF.
  3. During nighttime, PIR sensors detect motion.
  4. Each PIR controls ONLY its corresponding LED.
  5. LED remains ON for 15 seconds after last motion.
  6. If motion is detected again, the 15-second timer resets.

  Hardware:
  Arduino Uno, 4 PIR sensors, 4 LEDs and LDR module.

  =========================================================
*/


// ---------------------------------------------------------
// 1. PIN CONFIGURATION
// ---------------------------------------------------------

const int LDR_PIN = A0;

// Each PIR sensor has its own Arduino input pin.
// PIR 1 -> D2, PIR 2 -> D3, PIR 3 -> D4, PIR 4 -> D5.
const int pirPins[] = {2, 3, 4, 5};

// Each LED has its own Arduino output pin.
// LED 1 -> D8, LED 2 -> D9, LED 3 -> D10, LED 4 -> D11.
const int ledPins[] = {8, 9, 10, 11};


// Total number of zones
const int NUM_ZONES = 4;


// ---------------------------------------------------------
// 2. LDR CONFIGURATION
// ---------------------------------------------------------

// Adjust this value according to your LDR readings.
// If LDR reading is greater than this value,
// the system considers the environment DARK.

const int DARK_THRESHOLD = 500;


// ---------------------------------------------------------
// 3. LED TIMER CONFIGURATION
// ---------------------------------------------------------

// LED stays ON for 1.5 seconds after the last motion.
const unsigned long HOLD_TIME = 1500UL;


// ---------------------------------------------------------
// 4. ZONE VARIABLES
// ---------------------------------------------------------

// Stores the last motion detection time for each zone.
// Each zone has its own independent timer.

unsigned long lastMotionTime[NUM_ZONES] = {0};


// Stores whether each zone's LED is currently ON or OFF.
bool zoneActive[NUM_ZONES] = {false};


// ---------------------------------------------------------
// 5. FUNCTION: CONTROL INDIVIDUAL LED
// ---------------------------------------------------------

void setZoneLight(int zone, bool state) {

  // Only the LED belonging to this zone is controlled.
  digitalWrite(ledPins[zone], state ? HIGH : LOW);

  // Update the LED status in memory.
  zoneActive[zone] = state;
}


// ---------------------------------------------------------
// 6. FUNCTION: TURN ALL LEDs OFF
// ---------------------------------------------------------

void allLightsOff() {

  for (int i = 0; i < NUM_ZONES; i++) {

    // Turn OFF the LED of each zone.
    setZoneLight(i, false);

    // Reset each zone's timer.
    lastMotionTime[i] = 0;
  }
}


// ---------------------------------------------------------
// 7. SETUP FUNCTION
// ---------------------------------------------------------

void setup() {

  // Start Serial Monitor for debugging.
  Serial.begin(9600);

  // Configure LDR pin as input.
  pinMode(LDR_PIN, INPUT);

  // Configure all PIR and LED pins.
  for (int i = 0; i < NUM_ZONES; i++) {

    pinMode(pirPins[i], INPUT);
    pinMode(ledPins[i], OUTPUT);

  }

  // Initially turn OFF all LEDs.
  allLightsOff();

  Serial.println("==================================");
  Serial.println("  SMART STREET LIGHT SYSTEM READY");
  Serial.println("==================================");
  Serial.println("Allow PIR sensors to stabilize.");
  Serial.println("Each PIR controls its own LED.");
}


// ---------------------------------------------------------
// 8. MAIN LOOP
// ---------------------------------------------------------

void loop() {

  // Read the current LDR value.
  int lightValue = analogRead(LDR_PIN);

  // Determine whether it is dark.
  // This assumes LDR readings increase in darkness.
  bool isNight = (lightValue > DARK_THRESHOLD);


  // -------------------------------------------------------
  // DAYTIME CONDITION
  // -------------------------------------------------------

  if (!isNight) {

    // During daytime, all LEDs remain OFF.
    allLightsOff();

  }


  // -------------------------------------------------------
  // NIGHTTIME CONDITION
  // -------------------------------------------------------

  else {

    // Process each zone independently.
    for (int i = 0; i < NUM_ZONES; i++) {

      // Read the corresponding PIR sensor.
      bool motion = (digitalRead(pirPins[i]) == HIGH);


      // ---------------------------------------------------
      // MOTION DETECTED
      // ---------------------------------------------------

      if (motion) {

        // Update only this zone's motion timer.
        lastMotionTime[i] = millis();

        // Turn ON only this zone's LED.
        setZoneLight(i, true);

      }


      // ---------------------------------------------------
      // NO MOTION DETECTED
      // ---------------------------------------------------

      else {

        // Check whether this zone's LED is ON.
        // Also check whether 15 seconds have passed
        // since the last motion detected in this zone.

        if (zoneActive[i] &&
            millis() - lastMotionTime[i] >= HOLD_TIME) {

          // Turn OFF only this zone's LED.
          setZoneLight(i, false);

        }

      }

    }

  }


  // -------------------------------------------------------
  // 9. SERIAL MONITOR STATUS
  // -------------------------------------------------------

  // Print system status once every second.
  static unsigned long lastPrint = 0;

  if (millis() - lastPrint >= 1000UL) {

    lastPrint = millis();

    Serial.print("LDR: ");
    Serial.print(lightValue);

    Serial.print(" | Environment: ");
    Serial.print(isNight ? "DARK" : "BRIGHT");

    Serial.print(" | PIR: ");

    // Display all four PIR sensor readings.
    for (int i = 0; i < NUM_ZONES; i++) {

      Serial.print(digitalRead(pirPins[i]));
      Serial.print(" ");

    }

    Serial.print("| LEDs: ");

    // Display the status of all four LEDs.
    for (int i = 0; i < NUM_ZONES; i++) {

      Serial.print(zoneActive[i] ? "ON " : "OFF ");

    }

    Serial.println();

  }


  // Small delay to keep the loop stable.
  delay(20);

}
