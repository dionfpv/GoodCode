![GoodCode](./goodcode-banner.svg)

**GoodCode is flight controller firmware for FPV freestyle, with a focus on Juicy and Sbang. Both styles call for precise stick tracking through flowing combinations and a predictable stop after a sharp reversal.**

GoodCode is built for fully manual Acro flight, with AirMode off, direct stick input, and a small set of tuning parameters. The gyro runs at 32&nbsp;kHz. The flight controller calculates commands for all four motors at 8&nbsp;kHz and starts DShot transmission as soon as each new set of commands is ready.

## GoodCode Features

- **Bare metal, written from scratch.** The entire STM32H743 firmware, from peripheral drivers to the flight control loop, is written from scratch. It accesses the MCU registers directly, without a HAL or RTOS. GoodCode supports two SPI gyros, the ICM&#8288;-&#8288;42688&#8288;-&#8288;P and the IIM&#8288;-&#8288;42652.
- **Direct stick input.** Each new CRSF channel packet sets the target roll, pitch, and yaw rates. The flight control loop receives the command without additional stick smoothing.
- **Hybrid PID&nbsp;+&nbsp;FIR controller.** The PID compares the rate commanded by the pilot with the rate measured by the gyro. The FIR uses a short history of gyro measurements. A quad can be 20°&#8288;/&#8288;s below its target and already closing the gap, or it can be 20°&#8288;/&#8288;s below target and falling further behind. Recent measurements let the controller distinguish between those cases. The goal is precise tracking through a sequence of moves and predictable braking after a reversal.
- **32&nbsp;kHz gyro sampling and filtering.** The gyro delivers four samples per axis during each control cycle. Each sample passes through averaging and two filter stages. The second stage adjusts its bandwidth independently on roll, pitch, and yaw according to the difference between the commanded and measured rates. By the time the PID runs, all four samples have contributed to its gyro input.
- **Motor mixing that preserves axis proportions.** During combined roll, pitch, and yaw inputs, the mixer accounts for the available output range of all four motors. When headroom runs low, it scales the axis corrections together to preserve their proportions.
- **Synchronized DShot.** As soon as a new set of motor commands is ready, DMA starts the transfer to the ESCs. In flight, the measured time from the gyro data-ready signal to the start of DMA transmission averaged **16.57&nbsp;µs**.
- **Independent P, I, and D throttle curves.** Each gain has its own 11&#8288;-&#8288;point throttle curve. For example, you can add damping at full throttle while keeping the same response to a stick reversal at mid-throttle.
- **Automatic UART discovery.** GoodCode automatically finds the CRSF receiver and a compatible MSP&nbsp;DisplayPort video system on supported UARTs. Move either device to another supported port and the firmware finds it again. **Automatic TX&#8288;/&#8288;RX swapping is planned.** It will let you solder the two signal wires to either pad of the same UART pair, with the firmware selecting which pad transmits and which receives.
- **Guided setup agent.** The agent displays both sticks and switch positions as you move them, helps assign the arm, beeper, and turtle-mode switches, then guides you through gyro calibration, board orientation, and battery voltage checks. For motor mapping, select the motor you see spinning on the diagram and indicate its direction of rotation. The agent then walks you through a final check of all four outputs.

## Technical Specifications

| Component | Specification | Details |
|---|---|---|
| **Microcontroller** | **STM32H743&nbsp;·&nbsp;480&nbsp;MHz** | Arm Cortex&#8288;-&#8288;M7 core |
| Gyro | ICM&#8288;-&#8288;42688&#8288;-&#8288;P or IIM&#8288;-&#8288;42652&nbsp;· 32&nbsp;kHz&nbsp;ODR | One XYZ sample every 31.25&nbsp;µs |
| Gyro&nbsp;SPI&nbsp;read | 24&nbsp;MHz&nbsp;SPI clock | One command byte and six data bytes take 2.33&nbsp;µs on the wire |
| G1&nbsp;and&nbsp;G2 gyro filters | 32&nbsp;kHz | Both stages update with every gyro sample |
| D1&nbsp;and&nbsp;D2 filters | D1&nbsp;at&nbsp;32&nbsp;kHz, D2&nbsp;at&nbsp;8&nbsp;kHz with D32 enabled | With D32 off, both stages run at 8&nbsp;kHz |
| PID, mixer, and motor commands | 8&nbsp;kHz | One set of four motor commands every 125&nbsp;µs |
| ESC&nbsp;output | DShot600&nbsp;(default), DShot1200, DShot2400&nbsp;(?) | A 16&#8288;-&#8288;bit frame takes 26.67&nbsp;µs at DShot600 or 13.33&nbsp;µs at DShot1200 |
| Receiver | CRSF&nbsp;over&nbsp;UART&nbsp;· 420&nbsp;kbaud | Each channel packet updates the stick commands |
| Digital&nbsp;video | MSP&nbsp;DisplayPort over UART | The controller automatically detects compatible video systems |
