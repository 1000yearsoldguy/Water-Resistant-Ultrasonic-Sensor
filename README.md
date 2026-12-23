# AJ-SR04M Waterproof Ultrasonic Distance Sensor

Arduino library and example code for the AJ-SR04M waterproof ultrasonic distance sensor (sonar).

## Features

- **Waterproof** — IP67 rated for outdoor/liquid environments
- **Range** — 2 cm to 400 cm (configurable via `MAX_DISTANCE`)
- **Noise filtering** — Adaptive median + low-pass filter for stable readings
- **Low power** — 57600 baud serial output, 20 ms sample interval

## Hardware

| Pin | Arduino Pin | Description |
|-----|-------------|-------------|
| VCC | 5V          | Power supply |
| GND | GND         | Ground |
| TRIG | D15        | Trigger signal |
| ECHO | D2         | Echo signal |

## Quick Start

```cpp
#include <NewPing.h>

#define TRIGGER_PIN  15
#define ECHO_PIN     2
#define MAX_DISTANCE 400

NewPing sonar(TRIGGER_PIN, ECHO_PIN, MAX_DISTANCE);

void setup() {
  Serial.begin(57600);
}

void loop() {
  delay(20);
  int iterations = 10;
  float raw = ((sonar.ping_median(iterations) / 2) * 0.0343);
  
  // Adaptive low-pass filter: aggressive when jump > 60 cm, gentle otherwise
  static float filtered = 0;
  float diff = raw - filtered;
  filtered = (abs(diff) > 60) 
    ? (raw * 0.02) + (filtered * 0.98) 
    : (raw * 0.4) + (filtered * 0.6);
  
  Serial.print(filtered);
  Serial.println(" cm");
}
```

## Filtering Logic

The code implements a **two-stage filter**:

1. **Median filter** (`ping_median(10)`) — rejects impulse noise from multipath echoes
2. **Adaptive low-pass filter** — 
   - Large jumps (> 60 cm): 98% weight on history (rejects outliers)
   - Small jumps: 60% weight on new reading (tracks legitimate movement)

This handles both sensor glitches and real target motion without lag.

## Installation

1. Install **NewPing** library via Library Manager (`Sketch → Include Library → Manage Libraries`)
2. Open `sketch_jul10a.ino` in Arduino IDE
3. Select board/port and upload

## Output

```
Ping: 123 cm
Ping: 124 cm
Ping: 123 cm
```
*Sensor datasheet: AJ-SR04M (compatible with JSN-SR04T, HY-SRF05 waterproof variants)*