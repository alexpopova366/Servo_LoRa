<h1 align="center">Servo_LoRa</h1>

<p align="center">
  <b>Setting a servo angle over a 2.4 GHz LoRa link between two STM32F446RE boards</b>
</p>

<p align="center">
  <img alt="C" src="https://img.shields.io/badge/C-STM32%20HAL-A8B9CC?logo=c&logoColor=white">
  <img alt="STM32F446RE" src="https://img.shields.io/badge/MCU-2%C3%97%20STM32F446RE-03234B?logo=stmicroelectronics&logoColor=white">
  <img alt="SX1280" src="https://img.shields.io/badge/Radio-SX1280%20LoRa-1F6FEB">
  <img alt="STM32CubeIDE" src="https://img.shields.io/badge/IDE-STM32CubeIDE-03234B">
</p>

## Overview

This project joins the LoRa link of
[`LoRa_sx1280_Transmitter`](https://github.com/alexpopova366/LoRa_sx1280_Transmitter) /
[`LoRa_sx1280_Receiver`](https://github.com/alexpopova366/LoRa_sx1280_Receiver) with the servo control of
[`servo_90_degree`](https://github.com/alexpopova366/servo_90_degree). The transmitter sends a 1-byte angle,
and the receiver turns the servo to it.

```mermaid
flowchart LR
    tx["Servo_LoRa_Transmit<br/>STM32F446RE + SX1280"] -- "LoRa, 1 byte: angle" --> rx["Servo_LoRa<br/>STM32F446RE + SX1280"]
    rx -- "PWM, TIM2" --> servo((Servo))
    ldr["Light sensor<br/>ADC1"] -. "LightSensor mode" .-> rx
```

## Two modes of the receiver

Chosen by a define at the top of `Servo_LoRa/Core/Src/main.c`:

| Define | Behaviour |
|---|---|
| `LoRa` | Receives the angle and sets the servo (`Degree5_SetServoAngle`) |
| `LightSensor` (default) | Ignores the radio and follows the light measured on ADC1 (`Degree5_ReadADCAndControlServo`) |

## Hardware

| Part | Quantity |
|---|---|
| STM32F446RE (Nucleo) | 2 |
| SX1280 LoRa module, 3.3 V, on SPI1 | 2 |
| Servo, 5 V, on a PWM pin (TIM2) | 1 |
| Light sensor on ADC1 (receiver side) | 1 |

Radio settings as in the other LoRa projects: about 2.400 GHz, SF7, 400 kHz, coding rate 4/5, implicit
header with a 1-byte payload, CRC on.

## Running it

1. Open `Servo_LoRa` (receiver) and `Servo_LoRa_Transmit` (transmitter) in STM32CubeIDE.
2. Wire the SX1280 modules to SPI1 and the servo to the TIM2 PWM pin; power the servo from 5 V.
3. Flash both boards and power the receiver first.

To send 90°, the transmitter puts `{90}` into its packet buffer:

```c
uint8_t data[PACKET_SIZE] = {90};
```

## Troubleshooting

- **Servo does not move:** check the 5 V supply and the PWM signal.
- **No packets:** check the SPI wiring, the BUSY and RESET lines, and the distance between the modules.

## Author

**Aleksandra Popova**, RWTH Aachen University.
