# ESP32 DJI O3 RC ARM

This project allows an ESP32 to arm a DJI O3 Air Unit automatically after startup and while the goggles are powered. It emulates the minimum MSP flight-controller information needed by the Air Unit, so no flight controller or RC receiver is required.

The project no longer uses an RC channel to arm. It waits for MSP activity from the Air Unit, remains disarmed for 3 seconds, and then sends the armed status.

## Requirements

- ESP32 development board
- DJI O3 Air Unit
- DJI Goggles
- USB or 5 V supply for the ESP32
- A 3.3 V compatible UART connection

## ESP32 pin defaults

- MSP receive: GPIO16
- MSP transmit: GPIO17
- Optional battery voltage: GPIO34
- Status LED: GPIO2

GPIO16 and GPIO17 are the default UART pins. Cross the ESP32 and Air Unit UART connections: ESP32 TX -> Air Unit RX and ESP32 RX <- Air Unit TX. Verify that both devices share a common ground.

The status LED flashes while disarmed, including while waiting for Air Unit activity, and stays HIGH when armed.

The pin definitions can be changed near the top of `esp32_DJI_03_RC_ARM.ino`:

```cpp
#define MSP_RX_PIN 16
#define MSP_TX_PIN 17
#define ANALOG_IN 34
#define STATUS_LED_PIN 2
```

Use GPIO34 or another ADC1 input for battery voltage. Do not connect voltages above 3.3 V directly to an ESP32 input.

## Arduino IDE setup

1. Install the current ESP32 board package by Espressif Systems in Arduino IDE.
2. Download this repository and open `esp32_DJI_03_RC_ARM.ino`.
3. Select the matching ESP32 development board.
4. If needed, change `MSP_RX_PIN`, `MSP_TX_PIN`, `ANALOG_IN`, and `STATUS_LED_PIN` for the board and wiring.
5. Upload the sketch.
6. Power on the goggles.
7. Power on the Air Unit.
8. The sketch detects MSP activity, waits 3 seconds, and sends the arm state.

## Optional battery voltage

Connect a voltage divider between the regulated supply and ground, with the divider midpoint connected to GPIO34.

The sketch uses a 12-bit ESP32 ADC reading. `VOLT_DIVIDER` is initially set to 192, which scales the old 10-bit setting of 48 by four.

```cpp
#define VOLT_DIVIDER 192
```

Adjust `VOLT_DIVIDER` by comparing the displayed voltage with a multimeter. ESP32 ADC readings vary by board and attenuation, so verify the reading with the final divider and supply. Ensure the divider keeps the GPIO input at or below 3.3 V for the highest expected battery voltage.

## Debugging

Uncomment `#define DEBUG` in the sketch. Debug output is written to the ESP32 serial port at 115200 baud.
