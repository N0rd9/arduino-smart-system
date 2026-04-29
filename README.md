# Arduino Smart Sensor System

An Arduino automation project that reads analog sensor data and switches an LED based on a threshold. It is a compact example of sensor input, serial monitoring, and real-time output control.

## Features

- Reads analog sensor values from `A0`
- Prints live readings to the serial monitor
- Turns an LED on or off using a threshold comparison
- Uses a simple, easy-to-adjust control loop

## Hardware

- Arduino-compatible board
- Analog sensor connected to `A0`
- LED connected to digital pin `9`
- Resistor and jumper wires

## How It Works

The sketch reads a sensor value, prints it through serial, and compares it against a threshold of `500`. Values above the threshold turn the LED on; lower values turn it off.

```cpp
if (sensorValue > 500) {
  digitalWrite(ledPin, HIGH);
} else {
  digitalWrite(ledPin, LOW);
}
```

## Run

1. Open `main.ino` in the Arduino IDE.
2. Connect the sensor to `A0` and the LED to pin `9`.
3. Upload the sketch to the board.
4. Open the serial monitor at `9600` baud to inspect readings.

## Tech Stack

- Arduino
- C/C++
- Analog input
- Digital output
