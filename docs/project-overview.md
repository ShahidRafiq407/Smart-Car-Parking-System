# Two-Sensor Parking Gate

An Arduino parking model that counts available spaces and operates a servo barrier using separate infrared entry and exit sensors.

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
