# Lesson 2 - For Loop LED Sequence

An Arduino sketch demonstrating the use of for loops to control multiple LEDs in sequence, creating a "Knight Rider" or "Cylon" scanning effect.

## Overview

This project teaches intermediate Arduino concepts:
- Using for loops for iteration
- Controlling multiple outputs programmatically
- Creating timing-based animations
- Efficient pin initialization

## Hardware Required

- Arduino board (Uno, Nano, or compatible)
- 6 LEDs
- 6x 220 ohm resistors
- Breadboard and jumper wires

## Circuit Diagram

### Connections

Connect 6 LEDs to pins 2 through 7:

**For each LED (repeat for pins 2-7):**
- Arduino Pin (2-7) → 220Ω resistor → LED positive (long leg)
- LED negative (short leg) → GND

All LEDs should share a common ground connection on the breadboard.

## How It Works

1. **Setup Phase:**
   - Uses a for loop to configure pins 2-7 as OUTPUT
   - Demonstrates efficient initialization of multiple pins

2. **Loop Phase:**
   - **Forward sequence**: Lights LEDs from pin 2 to pin 7
     - Each LED turns on, delays, then turns off
   - **Reverse sequence**: Lights LEDs from pin 7 to pin 2
     - Creates a scanning/bouncing effect

## Code Explanation

```cpp
int timer = 100;  // Delay in milliseconds (controls speed)

void setup() {
  // Initialize all pins as outputs using a for loop
  for (int thisPin = 2; thisPin < 8; thisPin++) {
    pinMode(thisPin, OUTPUT);
  }
}

void loop() {
  // Forward sequence: pins 2 → 7
  for (int thisPin = 2; thisPin < 8; thisPin++) {
    digitalWrite(thisPin, HIGH);  // Turn on
    delay(timer);                 // Wait
    digitalWrite(thisPin, LOW);   // Turn off
  }

  // Reverse sequence: pins 7 → 2
  for (int thisPin = 7; thisPin >= 2; thisPin--) {
    digitalWrite(thisPin, HIGH);  // Turn on
    delay(timer);                 // Wait
    digitalWrite(thisPin, LOW);   // Turn off
  }
}
```

## Key Concepts

### For Loops

For loops have three parts:
1. **Initialization**: `int thisPin = 2` - sets starting value
2. **Condition**: `thisPin < 8` - loop continues while true
3. **Increment**: `thisPin++` - updates variable each iteration

```cpp
for (initialization; condition; increment) {
  // Code to repeat
}
```

### Incrementing vs Decrementing
- `thisPin++` increases by 1 (forward sequence)
- `thisPin--` decreases by 1 (reverse sequence)

### Loop Boundaries
- Forward: `thisPin < 8` means loop runs for values 2, 3, 4, 5, 6, 7
- Reverse: `thisPin >= 2` means loop runs for values 7, 6, 5, 4, 3, 2

## Adjusting the Speed

Change the `timer` variable to adjust animation speed:
- Smaller values = faster (e.g., `50`)
- Larger values = slower (e.g., `200`)

```cpp
int timer = 50;  // Fast animation
```

## Challenges & Extensions

Try these modifications to enhance your learning:

1. **Different patterns**:
   - Light all LEDs at once, then turn off in sequence
   - Random LED selection
   - Binary counter (LEDs represent binary digits)

2. **Variable speed**:
   - Make the animation speed up and slow down
   - Use potentiometer to control speed with analogRead()

3. **Persistence**:
   - Leave LEDs on instead of turning them off
   - Create a "fill up" effect

4. **More LEDs**:
   - Extend to use pins 2-13 for 12 LEDs

## Example Modifications

### Leave LEDs on (fill up effect):
```cpp
void loop() {
  // Turn on LEDs one by one
  for (int thisPin = 2; thisPin < 8; thisPin++) {
    digitalWrite(thisPin, HIGH);
    delay(timer);
  }

  // Turn off LEDs one by one
  for (int thisPin = 2; thisPin < 8; thisPin++) {
    digitalWrite(thisPin, LOW);
    delay(timer);
  }
}
```

### All on, then sequential off:
```cpp
void loop() {
  // Turn all on
  for (int thisPin = 2; thisPin < 8; thisPin++) {
    digitalWrite(thisPin, HIGH);
  }
  delay(timer);

  // Turn off one by one
  for (int thisPin = 2; thisPin < 8; thisPin++) {
    digitalWrite(thisPin, LOW);
    delay(timer);
  }
}
```

## Troubleshooting

**No LEDs light up:**
- Check power connections (GND)
- Verify LED polarity (long leg = positive)
- Test each LED individually

**Only some LEDs work:**
- Check resistor connections
- Verify pin numbers in code match hardware

**LEDs are dim:**
- Resistor value may be too high
- Try 150Ω or 220Ω resistors

**Sequence is wrong:**
- Verify loop boundaries (< 8, >= 2)
- Check pin numbers

## Learning Outcomes

After completing this lesson, you should understand:
- How to use for loops for repetitive tasks
- Incrementing and decrementing loop counters
- Creating sequences and patterns with multiple outputs
- The relationship between delay() and animation speed

## Source

Based on the official Arduino For Loop tutorial:
http://www.arduino.cc/en/Tutorial/ForLoop

Modified by Tom Igoe (2011)
Created by David A. Mellis (2006)

## License

Public Domain
