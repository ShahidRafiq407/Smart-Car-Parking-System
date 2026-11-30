# Two-Sensor Parking Gate

An Arduino parking model that counts available spaces and operates a servo barrier using separate infrared entry and exit sensors.

![Scale parking gate showing the servo barrier and infrared sensors](../assets/project.webp)

**Stage** · Bench prototype

## System overview

```mermaid
flowchart TD
    A["Entry and exit IR sensors"] --> B["Arduino timing and occupancy counter"]
    B["Arduino timing and occupancy counter"] --> C["Servo barrier"]
    B["Arduino timing and occupancy counter"] --> D["I2C capacity display"]
```

## Project notes

- The Arduino updates the space count and shows the result on an I2C LCD.
- A gate-close timeout handles the case where a vehicle triggers a sensor but does not pass through.

## Components

| Component | Use | Verified model or detail |
| --- | --- | --- |
| Arduino Uno | Counts available spaces and controls the barrier | The project README identifies the Uno. |
| Two FC-51 infrared modules | Detect entry and exit on the scale layout | Separate inputs in the Arduino sketch. |
| SG90 hobby servo | Moves the prototype barrier | PWM-style servo control signal. |
| 16 × 2 character LCD | Displays the current available-space count | I²C address 0x27. |

## Pin assignments

| Board | Signal | Pin | Notes |
| --- | --- | --- | --- |
| Arduino Uno | Entry infrared sensor | D3 | Input. |
| Arduino Uno | Exit infrared sensor | D4 | Input. |
| Arduino Uno | Barrier servo | D9 | Servo control signal. |

## Setup and verification

1. Open the Arduino sketch and install the Servo and LiquidCrystal_I2C libraries as needed. Check that the LCD reports the initial available-space count.
2. Test the entry and exit sensors one at a time with the barrier disconnected. Confirm that the count changes in the correct direction.
3. Attach the bench servo and confirm it opens, closes, and times out when a vehicle is detected without passing.

## Configuration notes

- Pin reference: car_parking_system.ino, SHA-256 prefix 8a1a24490e03. The project documentation identifies the Arduino Uno.
- The I²C LCD uses address 0x27 on the default board bus. The sketch does not explicitly assign SDA or SCL.

## Source files

- [source/firmware/LICENSE](../source/firmware/LICENSE)
- [source/firmware/car_parking_system/car_parking_system.ino](../source/firmware/car_parking_system/car_parking_system.ino)

## Release notes

- The component list comes from the local project README.

## Project images

![Original scale parking model showing the barrier servo and infrared sensors.](../assets/docs/parking-prototype.webp)
*Original scale parking model showing the barrier servo and infrared sensors.*
