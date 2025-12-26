# LED Distance Indicator with NeoPixels

An advanced Arduino project that uses an HC-SR04 ultrasonic sensor to measure distance and displays it visually on an Adafruit NeoPixel LED strip with color-coded feedback.

## Overview

This project teaches advanced Arduino concepts:
- Integrating external libraries
- Working with ultrasonic sensors
- Controlling addressable RGB LEDs (NeoPixels)
- Color mapping and interpolation
- Sensor smoothing and noise reduction
- Serial communication for debugging

## Hardware Required

- Arduino board (Uno, Nano, or compatible)
- HC-SR04 Ultrasonic Distance Sensor
- Adafruit NeoPixel LED strip (8 pixels)
- Breadboard and jumper wires
- External 5V power supply for NeoPixels (recommended for strips > 8 LEDs)

## Required Libraries

This sketch requires the Adafruit NeoPixel library:

**Installation:**
1. Open Arduino IDE
2. Go to Sketch → Include Library → Manage Libraries
3. Search for "Adafruit NeoPixel"
4. Install the latest version

**Or download from:**
https://github.com/adafruit/Adafruit_NeoPixel

## Circuit Diagram

### NeoPixel Connections

- NeoPixel Data IN → Pin 10
- NeoPixel VCC → 5V (use external power for longer strips)
- NeoPixel GND → GND

**Important:** For strips with more than 8 pixels, use an external 5V power supply. Connect Arduino GND to power supply GND (common ground).

### HC-SR04 Sensor Connections

- VCC → 5V
- GND → GND
- TRIG → Pin 4
- ECHO → Pin 5

## How It Works

### Distance Measurement

The HC-SR04 sensor measures distance using ultrasound:
1. Trigger pin sends out ultrasonic pulse
2. Sound waves bounce off objects
3. Echo pin receives the reflection
4. Distance = (time × speed of sound) / 2

### Visual Feedback

The NeoPixel strip changes color based on distance:

| Distance | Color | Meaning |
|----------|-------|---------|
| < 10 cm | Red | Too close! |
| 10-35 cm | Red → Yellow | Getting closer |
| 35-60 cm | Yellow → Green | Safe distance |
| > 60 cm | Green | Far away |

Color smoothly transitions between states for intuitive feedback.

### Noise Reduction

The sketch includes smoothing to prevent flickering:
- Limits rapid distance changes to ±10 cm between readings
- Reduces sensor noise and jitter
- Creates more stable visual output

## Code Explanation

### Configuration
```cpp
#define LED_PIN 10   // NeoPixel data pin
#define TRIG 4       // Ultrasonic trigger
#define ECHO 5       // Ultrasonic echo

#define MARGIN 10    // Max change between readings (cm)
#define CLOSE 10     // Red threshold (cm)
#define FAR 60       // Green threshold (cm)

// Initialize 8-pixel strip
Adafruit_NeoPixel strip = Adafruit_NeoPixel(8, LED_PIN, NEO_GRB + NEO_KHZ800);
```

### Distance Measurement
```cpp
long getDistance() {
  long duration, distance;

  // Send 10μs pulse
  digitalWrite(TRIG, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG, LOW);

  // Measure echo duration
  duration = pulseIn(ECHO, HIGH);

  // Convert to centimeters
  // Speed of sound: 29.1 μs per cm (round trip)
  distance = (duration/2) / 29.1;

  return distance;
}
```

### Color Mapping
```cpp
void loop() {
  long distance = getDistance();

  // Smooth out noise
  if(lastDistance != NULL) {
    distance = constrain(distance, lastDistance - MARGIN, lastDistance + MARGIN);
  }

  int mid = (CLOSE + FAR) / 2;  // Midpoint = 35 cm

  // Far: pure green
  if(distance > FAR) {
    colorWipe(strip.Color(0, 255, 0), 0);

  // Close: pure red
  } else if(distance < CLOSE) {
    colorWipe(strip.Color(255, 0, 0), 0);

  // Middle range: interpolate colors
  } else {
    if(distance > mid) {
      // Far side: fade out red, keep green
      int r = map(distance, mid, FAR, 255, 0);
      colorWipe(strip.Color(r, 255, 0), 0);
    } else {
      // Close side: fade in green, keep red
      int g = map(distance, CLOSE, mid, 0, 255);
      colorWipe(strip.Color(255, g, 0), 0);
    }
  }

  lastDistance = distance;
  delay(250);  // Update 4 times per second
}
```

### Setting All Pixels
```cpp
void colorWipe(uint32_t c, uint8_t wait) {
  for(uint16_t i = 0; i < strip.numPixels(); i++) {
    strip.setPixelColor(i, c);
    strip.show();
    delay(wait);
  }
}
```

## Key Concepts

### The map() Function

`map()` rescales a value from one range to another:

```cpp
int r = map(distance, mid, FAR, 255, 0);
//         ↑          ↑--------↑  ↑-----↑
//         value    input range  output range
```

When distance = mid (35), r = 255 (full red)
When distance = FAR (60), r = 0 (no red)

### NeoPixel Color Format

Colors are created with RGB values (0-255):
```cpp
strip.Color(red, green, blue)
strip.Color(255, 0, 0)     // Pure red
strip.Color(0, 255, 0)     // Pure green
strip.Color(255, 255, 0)   // Yellow
strip.Color(128, 128, 128) // Gray
```

### Constrain Function

Limits a value to a specified range:
```cpp
distance = constrain(distance, lastDistance - MARGIN, lastDistance + MARGIN);
```

Prevents jumps larger than ±10 cm between readings.

## Serial Monitor Output

The sketch prints distance to Serial Monitor (9600 baud):
```
37 cm
42 cm
Out of range
15 cm
```

Use this for debugging and calibration.

## Customization

### Adjust Distance Thresholds
```cpp
#define CLOSE 5      // Red at 5 cm
#define FAR 100      // Green at 100 cm
```

### Change Update Rate
```cpp
delay(100);  // Update 10 times per second (faster)
delay(500);  // Update 2 times per second (slower)
```

### Different Noise Filtering
```cpp
#define MARGIN 20    // Allow larger jumps
#define MARGIN 5     // More aggressive smoothing
```

### More Pixels
```cpp
Adafruit_NeoPixel strip = Adafruit_NeoPixel(16, LED_PIN, NEO_GRB + NEO_KHZ800);
```

## Challenges & Extensions

1. **Rainbow mode**: Create a full spectrum from red → yellow → green → blue
2. **Distance display**: Show actual distance using pixel count (closer = more pixels)
3. **Proximity alarm**: Add buzzer that beeps faster when closer
4. **Multi-zone**: Different color patterns for different distance zones
5. **Motion detection**: Detect movement by tracking distance changes
6. **Animation effects**: Add sparkles, fades, or chase patterns
7. **Potentiometer control**: Adjust thresholds with analog input

## Example Extension: Pixel Count Display

```cpp
void loop() {
  long distance = getDistance();

  // Map distance to pixel count (0-8)
  int numPixels = map(distance, CLOSE, FAR, 8, 0);
  numPixels = constrain(numPixels, 0, 8);

  // Light up numPixels in red
  for(int i = 0; i < strip.numPixels(); i++) {
    if(i < numPixels) {
      strip.setPixelColor(i, strip.Color(255, 0, 0));
    } else {
      strip.setPixelColor(i, strip.Color(0, 0, 0));
    }
  }
  strip.show();

  delay(250);
}
```

## Troubleshooting

**NeoPixels don't light up:**
- Check data pin connection (pin 10)
- Verify power supply (5V and GND)
- Ensure library is installed
- Try strip.begin() in setup

**Erratic colors/flickering:**
- Add decoupling capacitor (1000μF) across power supply
- Use external power for longer strips
- Increase MARGIN for more smoothing
- Check for loose connections

**Distance readings incorrect:**
- Verify TRIG and ECHO pins
- Ensure sensor has clear line of sight
- Test sensor independently with Serial Monitor
- Some surfaces absorb ultrasound (fabric, foam)

**"Out of range" errors:**
- Sensor range: 2-400 cm
- Avoid angled surfaces (reflect sound away)
- Ensure nothing blocking sensor

**NeoPixels wrong color:**
- Some strips use NEO_RGB instead of NEO_GRB
- Try: `Adafruit_NeoPixel strip = Adafruit_NeoPixel(8, LED_PIN, NEO_RGB + NEO_KHZ800);`

## Power Considerations

NeoPixels draw significant current:
- Each pixel: ~60mA at full white
- 8 pixels: up to 480mA
- Arduino USB: 500mA limit

**For longer strips (>8 pixels):**
- Use external 5V power supply (2A or more)
- Connect Arduino GND to power supply GND
- Power NeoPixels from external supply, not Arduino

## Safety Notes

- Never connect NeoPixels directly to Arduino if strip has >30 pixels
- Always connect external power supply GND to Arduino GND
- Add 300-500Ω resistor between Arduino and NeoPixel data line (optional but recommended)

## Learning Outcomes

After completing this project, you should understand:
- How to integrate and use external libraries
- Working with ultrasonic distance sensors
- Controlling addressable RGB LEDs
- Color space manipulation and interpolation
- The map() and constrain() functions
- Sensor noise reduction techniques
- Serial debugging for sensor projects

## References

- HC-SR04 code adopted from: http://www.instructables.com/id/Simple-Arduino-and-HC-SR04-Example/
- NeoPixel library: https://github.com/adafruit/Adafruit_NeoPixel
- Adafruit NeoPixel guide: https://learn.adafruit.com/adafruit-neopixel-uberguide

## Author

Joshua Shanks

## License

Original work - free to use and modify
