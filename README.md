# ESP32 DJI O3 RC ARM

This project allows an ESP32 to arm a DJI O3 Air Unit automatically after startup and while the goggles are powered. It emulates the minimum MSP flight-controller information needed by the Air Unit, so no flight controller or RC receiver is required.

The project no longer uses an RC channel to arm. It waits for MSP activity from the Air Unit, remains disarmed for 3 seconds, and then sends the armed status.

This is a one-way MSP emulator: incoming bytes are used to detect Air Unit activity and then discarded; incoming commands are not processed.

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

## PlatformIO setup

1. Install the PlatformIO IDE extension in Visual Studio Code.
2. Open this repository folder as a PlatformIO project.
3. The included `platformio.ini` targets the standard ESP32 DevKit (`esp32dev`) using the Arduino framework.
4. Use the `esp32dev` environment and PlatformIO's Build command to compile, then Upload to flash the board.
5. Power on the goggles, then the Air Unit. The sketch detects MSP activity, waits 3 seconds, and sends the arm state.

The CP2102 on many ESP32 boards is only the USB-to-serial adapter. If the ESP32 module is an ESP32-S3, ESP32-C3, or another variant rather than the original ESP32, its PlatformIO board ID and possibly its pins will differ from this default.

## Optional battery voltage

Battery voltage sensing is disabled by default because no voltage divider is connected. Do not connect the battery directly to GPIO34.

To enable it for a battery up to 25.2 V, install these two resistors:

- 39 kOhm from battery positive to GPIO34
- 5.1 kOhm from GPIO34 to ground

Connect ESP32 ground to battery ground. At 25.2 V, this divider brings GPIO34 to about 2.91 V. Never connect battery positive directly to GPIO34. Then build/upload using the `esp32dev-voltage` PlatformIO environment.

The voltage calculation uses ESP32-calibrated millivolt readings and the resistor values defined near the top of the sketch. If you use different resistors, update `BATTERY_DIVIDER_TOP_OHMS` and `BATTERY_DIVIDER_BOTTOM_OHMS` to match. After wiring, compare the OSD voltage with a multimeter; ESP32 ADC readings can still vary slightly by board.

## Debugging

Uncomment `#define DEBUG` in the sketch. Debug output is written to the ESP32 serial port at 115200 baud. PlatformIO's monitor is configured to use 115200 baud.
