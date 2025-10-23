# Traffic Light with Crosswalk Simulator

An intermediate Arduino project that simulates a traffic light system with pedestrian crosswalk functionality. Features button-activated crosswalk signals and interrupt-driven input.

## Overview

This project teaches advanced Arduino concepts:
- Hardware interrupts for responsive button handling
- State management for complex systems
- Multiple timing patterns and sequences
- Volatile variables for interrupt safety
- Coordinating multiple outputs

## Hardware Required

- Arduino board (Uno, Nano, or compatible)
- 5 LEDs (Red, Yellow, Green for traffic + Red, Green for walk signal)
- 5x 220 ohm resistors (for LEDs)
- Pushbutton
- 10K ohm resistor (pull-down for button)
- Breadboard and jumper wires

## Circuit Diagram

### LED Connections

**Traffic Light:**
- Pin 10 → 220Ω resistor → Red LED → GND
- Pin 11 → 220Ω resistor → Yellow LED → GND
- Pin 12 → 220Ω resistor → Green LED → GND

**Crosswalk Signal:**
- Pin 8 → 220Ω resistor → Red LED → GND
- Pin 9 → 220Ω resistor → Green LED → GND

**Button:**
- One side → +5V
- Same side → 10K resistor → GND
- Other side → Pin 2 (Interrupt 0)

### Reference Wiring

See example wiring diagram at:
http://fritzing.org/projects/digital-inputoutput-traffic-light/

## How It Works

### Traffic Light Cycle

The traffic light continuously cycles through:
1. Green (go) - 2.5 seconds
2. Yellow (caution) - 2.5 seconds
3. Red (stop) - 2.5 seconds
4. Back to Green

### Crosswalk Activation

When the crosswalk button is pressed:
1. The system waits until the traffic light turns RED
2. Walk signal turns GREEN (safe to cross) - 2.5 seconds
3. Walk signal FLASHES RED (finish crossing) - 4 quick flashes
4. Walk signal returns to solid RED

### Interrupt-Driven Input

The button uses hardware interrupts (interrupt 0 on pin 2):
- Button presses are detected immediately, even during delays
- No polling required - more efficient than checking in loop()
- Sets `needsWalk` flag for processing during next red light

## Code Explanation

### Pin Definitions
```cpp
const int RED_TRAFFIC = 10;
const int YELLOW_TRAFFIC = 11;
const int GREEN_TRAFFIC = 12;
const int RED_WALK = 8;
const int GREEN_WALK = 9;
const int BUTTON = 2;
```

### Key Variables
```cpp
int traffic_timer = 2500;              // Time for each traffic light
int walk_timer = 2500;                 // Time for walk signal
int currentTrafficLight = RED_TRAFFIC; // Track current state
volatile boolean needsWalk = false;    // Crosswalk request flag
```

**Note:** `needsWalk` is `volatile` because it's modified in an interrupt handler and read in the main loop.

### Setup
```cpp
void setup() {
  // Configure all LED pins as outputs
  for(int pin = 8; pin < 13; pin++) {
    pinMode(pin, OUTPUT);
  }

  pinMode(BUTTON, INPUT);

  // Attach interrupt: pin 2 = interrupt 0
  attachInterrupt(0, buttonPress, CHANGE);

  digitalWrite(RED_WALK, HIGH);  // Start with red walk signal
}
```

### Main Functions

**Traffic Light Cycling:**
```cpp
int cycleTrafficLight(int current) {
  int next = current - 1;  // Move to next light
  if(next < RED_TRAFFIC) {
    next = GREEN_TRAFFIC;  // Wrap back to green
  }
  digitalWrite(current, LOW);   // Turn off current
  digitalWrite(next, HIGH);     // Turn on next
  return next;
}
```

**Crosswalk Sequence:**
```cpp
void crosswalk() {
  // Green walk signal
  digitalWrite(GREEN_WALK, HIGH);
  digitalWrite(RED_WALK, LOW);
  delay(walk_timer);

  digitalWrite(GREEN_WALK, LOW);

  // Flash red walk signal 4 times
  for(int i = 0; i < 4; i++) {
    digitalWrite(RED_WALK, HIGH);
    delay(walk_timer / 4);
    digitalWrite(RED_WALK, LOW);
    delay(walk_timer / 6);
  }

  digitalWrite(RED_WALK, HIGH);
  needsWalk = false;  // Reset flag
}
```

**Interrupt Handler:**
```cpp
void buttonPress() {
  needsWalk = true;  // Set flag when button pressed
}
```

**Main Loop:**
```cpp
void loop() {
  currentTrafficLight = cycleTrafficLight(currentTrafficLight);

  // Only activate crosswalk when traffic is red
  if(currentTrafficLight == RED_TRAFFIC && needsWalk) {
    crosswalk();
  } else {
    delay(traffic_timer);
  }
}
```

## Key Concepts

### Hardware Interrupts

Interrupts allow the Arduino to respond immediately to events:
- `attachInterrupt(interrupt, function, mode)`
- Interrupt 0 = Pin 2, Interrupt 1 = Pin 3
- `CHANGE` mode triggers on any state change
- Other modes: `RISING`, `FALLING`, `LOW`

### Volatile Variables

Variables modified in interrupts must be declared `volatile`:
```cpp
volatile boolean needsWalk = false;
```

This tells the compiler the variable can change unexpectedly, preventing optimization issues.

### State Management

The sketch tracks system state to coordinate multiple components:
- Current traffic light position
- Crosswalk request status
- Timing for different sequences

## Timing Adjustments

Adjust these variables to change behavior:

```cpp
int traffic_timer = 5000;  // 5 second traffic lights
int walk_timer = 3000;     // 3 second walk signal
```

## Challenges & Extensions

1. **Realistic timing**: Make green light longer than yellow
2. **Yellow before green**: Add yellow light when transitioning from red to green
3. **Multiple crosswalks**: Add crosswalk signals for perpendicular traffic
4. **Sound effects**: Add piezo buzzer for walk signal
5. **Debouncing**: Prevent multiple button presses during same cycle
6. **Display countdown**: Add 7-segment display showing time remaining

## Example Extension: Different Light Durations

```cpp
void loop() {
  currentTrafficLight = cycleTrafficLight(currentTrafficLight);

  int currentTimer;
  // Green light is longer
  if(currentTrafficLight == GREEN_TRAFFIC) {
    currentTimer = 5000;
  // Yellow is shorter
  } else if(currentTrafficLight == YELLOW_TRAFFIC) {
    currentTimer = 1500;
  } else {
    currentTimer = 3000;
  }

  if(currentTrafficLight == RED_TRAFFIC && needsWalk) {
    crosswalk();
  } else {
    delay(currentTimer);
  }
}
```

## Troubleshooting

**Button doesn't work:**
- Check interrupt is on pin 2
- Verify pull-down resistor
- Try changing CHANGE to RISING in attachInterrupt()

**Crosswalk activates at wrong time:**
- Check logic in loop() - should only trigger when RED
- Verify needsWalk is being reset in crosswalk()

**Lights stay on:**
- Ensure previous light is turned off in cycleTrafficLight()
- Check LED connections

**Unpredictable behavior:**
- Confirm needsWalk is declared volatile
- Check for loose connections

## Learning Outcomes

After completing this project, you should understand:
- How to use hardware interrupts for responsive input
- Why volatile variables are needed with interrupts
- State management in embedded systems
- Creating complex timing sequences
- Coordinating multiple outputs with conditional logic

## Author

Joshua Shanks

## License

Original work - free to use and modify
