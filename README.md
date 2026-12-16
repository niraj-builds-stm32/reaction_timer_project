# STM32 Reaction Timer

A reaction timer built on the **STM32 Nucleo-F446RE**. A red LED tells you to wait, then a green LED lights up after a random delay. Press the button as fast as you can, and the reaction time is measured by a hardware timer with **1 µs resolution** and printed to a serial terminal on your laptop.

**Demo video:** <!-- TODO: paste LinkedIn / YouTube link -->



## Features

- 1 µs timing resolution from a free-running 32-bit hardware timer (TIM2)
- Button handled by an EXTI interrupt, so the timestamp is captured at the exact moment of the press
- Red LED = wait, green LED = go
- False-start detection: pressing early blinks the red LED three times and prints "Too early!"
- Random 1 to 4 second wait, seeded from the timer counter
- Results sent over UART (USART2) through the ST-Link virtual COM port

## Hardware

| Part | Details |
|---|---|
| Board | STM32 Nucleo-F446RE |
| Red LED | PA6 (Arduino D12) through a 1 kΩ resistor |
| Green LED | PA7 (Arduino D11) through two 100 Ω resistors in series (200 Ω) |
| Button | Onboard user button B1 on PC13 (falling edge) |
| Serial | USART2, 115200 baud, 8N1, via the ST-Link virtual COM port |

Both LED cathodes go to the board's GND.

## Software and tools

- STM32CubeIDE and STM32CubeMX, HAL drivers
- PuTTY (or any serial terminal) at 115200 baud

## Clock and timer configuration

| Item | Value |
|---|---|
| System clock | 84 MHz (HSI, PLL) |
| TIM2 clock | 84 MHz (APB1 prescaler /2, so the timer clock is doubled) |
| TIM2 prescaler | 83, so the counter runs at 84 MHz / 84 = **1 MHz** (1 tick = 1 µs) |
| TIM2 period | 4294967295 (32-bit, no overflow concern for a reaction test) |

## How it works


Press start button
   -> PC13 falling edge -> EXTI interrupt
   -> ISR saves the TIM2 count and sets press_flag
   -> main loop: red LED on, wait a random 1-4 s
   -> red off, green on, save the start count
   -> second press: the ISR saves the stop count
   -> main loop: reaction = stop - start, print it over UART


The firmware is a small state machine in the main loop:

| State | Meaning | Red LED | Green LED |
|---|---|---|---|
| `ST_IDLE` | Waiting for the button to start a round | off | off |
| `ST_WAITING` | Random wait, don't press | on | off |
| `ST_GO` | Timer running, press now | off | on |

Pressing during `ST_WAITING` is a false start.

### Design decisions

- **Timestamp inside the ISR.** The counter value is read in the interrupt callback, before any printing. UART transmission takes milliseconds, so printing first would corrupt the measurement.
- **ISR only sets a flag.** All decisions and printing happen in the main loop.
- **Software debounce.** Presses within 50 ms of the previous one are ignored.
- **Integer formatting.** The time is printed as `ms.µs` using integer math, because `printf` with floats is disabled by default in newlib-nano.

## Sample output


Reaction timer. Press the blue button to start.
Get ready...
<img width="956" height="540" alt="Screenshot 2026-12-14 135947" src="https://github.com/user-attachments/assets/8b6be085-e0b7-43c2-a936-fa0686172e67" />

    
Get ready...
Too early! Press to retry.

**My results over 10 rounds:** 
[main.c](https://github.com/user-attachments/files/36471508/main.c)
<img width="720" height="1280" alt="reaction wiring" src="https://github.com/user-attachments/assets/fc0657fb-1951-4389-a813-5e6beda7698f" />


<img width="956" height="540" alt="Screenshot 2026-12-14 140318" src="https://github.com/user-attachments/assets/6f58ce26-3220-47cc-8e65-fc0c338eb34b" />
<img width="956" height="540" alt="Screenshot 2026-12-14 140318" src="https://github.com/user-attachments/assets/b10d4f14-3e38-498e-bfbb-9de99e42eada" />


## Build and run

1. Clone the repo and open the project in STM32CubeIDE.
2. Build the project and flash it to the Nucleo with **Run**.
3. Open a serial terminal on the ST-Link COM port at 115200 baud.
4. Press the reset button, then press the blue button to start a round.

Note: if you regenerate code in CubeMX, keep your own code inside the `USER CODE BEGIN/END` blocks, or it will be overwritten.

## Problems I ran into

- **Times were 84 times too large.**
-<img width="956" height="540" alt="Screenshot 2026-12-14 134232" src="https://github.com/user-attachments/assets/c2e34bfc-8487-4279-8227-81b7a5af0767" />

-
-    The TIM2 prescaler was 0, so the counter ran at 84 MHz instead of 1 MHz. Setting the prescaler to 83 in CubeMX gave an accurate 1 MHz tick.
- **Build errors and an empty main loop.** A missing closing brace caused "invalid storage class" errors, and regenerating code wiped my loop because it sat outside the `USER CODE` markers. Fixed by matching the braces and keeping all application code inside the markers.

## Limitations and next steps

- The 1 µs figure is the timer's resolution. The real accuracy of a human reaction measurement is limited by the mechanical button and the LED, so treat results as reliable to about a millisecond, not a microsecond.
- Possible improvements: track the best time across rounds, average several rounds, and replace the random wait with a TIM3 one-shot interrupt so the whole flow is timer-driven.

## Author

Niraj Prasad
