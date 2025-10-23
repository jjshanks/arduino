# Lesson 1 - Button Controlled LED

A basic Arduino sketch that demonstrates digital input and output by controlling an LED with a pushbutton.

## Overview

This project teaches fundamental Arduino concepts:
- Reading digital input from a button
- Writing digital output to an LED
- Using pinMode to configure pins
- Basic if/else control flow

## Hardware Required

- Arduino board (Uno, Nano, or compatible)
- LED (or use built-in LED on pin 13)
- Pushbutton
- 10K ohm resistor (for pull-down)
- 220 ohm resistor (for LED, if using external LED)
- Breadboard and jumper wires

## Circuit Diagram

### Connections

**LED:**
- LED positive (long leg) → Pin 13
- LED negative (short leg) → 220Ω resistor → GND

**Note:** Most Arduino boards have a built-in LED on pin 13, so you can test without an external LED.

**Button:**
- One side of button → +5V
- Same side of button → 10K resistor → GND
- Other side of button → Pin 2

The 10K resistor acts as a pull-down resistor, ensuring the pin reads LOW when the button is not pressed.

## How It Works

1. **Setup Phase:**
   - Pin 13 (LED) is configured as OUTPUT
   - Pin 2 (button) is configured as INPUT

2. **Loop Phase:**
   - Read the button state from pin 2
   - If button is pressed (HIGH):
     - Turn LED ON
   - If button is not pressed (LOW):
     - Turn LED OFF

## Code Explanation

```cpp
const int buttonPin = 2;     // Button connected to pin 2
const int ledPin = 13;       // LED connected to pin 13

int buttonState = 0;         // Variable to store button state

void setup() {
  pinMode(ledPin, OUTPUT);   // Set LED pin as output
  pinMode(buttonPin, INPUT); // Set button pin as input
}

void loop() {
  buttonState = digitalRead(buttonPin);  // Read button state

  if (buttonState == HIGH) {
    digitalWrite(ledPin, HIGH);  // Turn LED on
  } else {
    digitalWrite(ledPin, LOW);   // Turn LED off
  }
}
```

## Key Concepts

### Digital I/O
- **digitalRead()**: Reads the state of a digital pin (HIGH or LOW)
- **digitalWrite()**: Sets a digital pin to HIGH or LOW
- **pinMode()**: Configures a pin as INPUT or OUTPUT

### Pull-down Resistor
The 10K resistor connected to ground ensures the input pin has a defined state (LOW) when the button is not pressed. Without this resistor, the pin would "float" and give unpredictable readings.

## Challenges & Extensions

Once you understand this basic sketch, try these modifications:

1. **Reverse the behavior**: Make the LED turn off when button is pressed
2. **Add more LEDs**: Control multiple LEDs with the same button
3. **Toggle mode**: Make the LED toggle on/off with each button press (requires debouncing)
4. **Blink on press**: Make the LED blink while the button is held

## Troubleshooting

**LED doesn't light up:**
- Check LED polarity (long leg = positive)
- Verify LED is connected to pin 13
- Test with built-in LED on pin 13

**LED always on or always off:**
- Check button wiring
- Verify pull-down resistor is connected
- Test button with multimeter

**Erratic behavior:**
- Button may need debouncing (add 0.1μF capacitor across button)
- Check for loose connections

## Source

Based on the official Arduino Button tutorial:
http://www.arduino.cc/en/Tutorial/Button

Modified by Tom Igoe (2011)
Original by DojoDave (2005)

## License

Public Domain
