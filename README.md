# STM32 HAL Peripheral Implementations & Embedded C Labs

Embedded firmware implementations developed in **C** for the **STM32F103C8Tx** (ARM Cortex-M3) microcontroller using **STM32CubeIDE** and the **STM32 HAL Library**. The repository demonstrates interrupt-driven serial/sensor telemetry, multi-channel DMA-assisted robotic gripper control, and non-blocking EXTI/PWM state-machine lighting control.

---

## Development Status

* **Project Stage:** **Active Development (Work in Progress).**
* **Current & Upcoming Modules:** Core UART/I2C telemetry, multi-channel ADC-DMA PWM control, and debounced EXTI state machines are implemented and verified. Additional firmware labs—including **SPI peripheral drivers, hardware timer input capture, and FreeRTOS task scheduling**—are actively being developed and added incrementally.

---

## Repository Structure

```text
stm32-hal-peripheral-labs/
├── 01-uart-i2c-telemetry/
│   ├── main.c                # Interrupt-driven UART command parser & I2C sensor telemetry framing
│   └── uart-i2c.png          # STM32CubeMX pinout configuration (USART1 & I2C1)
├── 02-adc-dma-servo-pwm/
│   ├── main.c                # 3-channel ADC scan with DMA, 3-axis servo PWM & timer interrupt feedback
│   └── adc-dma-pwm.png       # STM32CubeMX pinout configuration (ADC1, TIM3 PWM, GPIO & USART1)
├── 03-exti-pwm-led-modes/
│   ├── main.c                # Debounced EXTI mode switcher & non-blocking 12-bit PWM LED controller
│   └── led.png               # STM32CubeMX pinout configuration (ADC1_IN0, EXTI1 & TIM1_CH1)
└── README.md                 # Project documentation
```

---

## Module Details & Pinout Diagrams

### 1. Interrupt-Driven UART–I2C Telemetry Bridge (`01-uart-i2c-telemetry/`)
* **Peripherals:** `USART1` (`PA9` TX, `PA10` RX @ 115200 baud), `I2C1` (`PB6` SCL, `PB7` SDA @ 100 kHz).
* **Architecture:** Uses non-blocking byte reception (`HAL_UART_Receive_IT`) to validate incoming command headers (`'x'`), reads 16-bit and 8-bit sensor registers over `I2C1`, and packs a 4-byte MSB/LSB telemetry frame (`[Header, Temp_MSB, Temp_LSB, Battery]`).

![UART-I2C Pinout](01-uart-i2c-telemetry/uart-i2c.png)

---

### 2. Multi-Channel ADC-DMA 3-Axis Robotic Gripper Controller (`02-adc-dma-servo-pwm/`)
* **Peripherals:** `ADC1` Scan Mode (`PA0`, `PA1`, `PA2`) with `DMA1` Channel 1 circular transfer, `TIM3` 50Hz PWM (`CH1` on `PA6`, `CH2` on `PA7`, `CH3` on `PB0`), `TIM1` 10Hz Base Interrupt, `PD1` digital touch input (`AFIO PD01` remap), and `PC13` status indicator.
* **Architecture:** Continuously samples 3 potentiometers via DMA without CPU overhead and maps each joint to its kinematic pulse width: Lower Arm (`1000–1500 µs`, $0^\circ\text{–}90^\circ$), Elbow (`1000–2000 µs`, $-90^\circ\text{–}+90^\circ$), and Gripper (`1000–1166 µs`, $0^\circ\text{–}30^\circ$). A non-blocking `TIM1` ISR monitors the touch sensor (`PD1`) to toggle `PC13` upon object contact.

![Gripper Pinout](02-adc-dma-servo-pwm/adc-dma-pwm.png)

---

### 3. Debounced EXTI & Non-Blocking 12-Bit PWM LED Controller (`03-exti-pwm-led-modes/`)
* **Peripherals:** `EXTI1` rising-edge interrupt (`PA1` push-button with internal pull-down), `ADC1` Channel 0 (`PA0` potentiometer), and `TIM1` Channel 1 (`PA8`, 12-bit PWM period `0–4095`).
* **Architecture:** Implements a 200 ms `HAL_GetTick()` software-debounced external interrupt callback to cycle through three non-blocking lighting modes (static 1:1 brightness, breathing fade, and strobe), dynamically adjusting duty cycle or transition speed from the 12-bit ADC potentiometer reading.

![LED Modes Pinout](03-exti-pwm-led-modes/led.png)

---

## Toolchain & Hardware

* **Microcontroller:** STM32F103C8Tx (LQFP48, ARM Cortex-M3)
* **Language & Libraries:** Embedded C, STM32 HAL Drivers
* **IDE & Tools:** STM32CubeIDE, STM32CubeMX, ST-Link (SWD)

---

## Author

**Mehmet Tosun**  
Electronics and Communications Engineering — Yıldız Technical University  
[LinkedIn](https://www.linkedin.com/in/mehmet-tosun-850849379)
