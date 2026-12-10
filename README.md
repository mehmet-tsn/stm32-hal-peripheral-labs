# STM32 HAL Peripheral Implementations & Embedded C Labs

Embedded firmware implementations developed in **C** for the **STM32F103C8Tx** (ARM Cortex-M3) microcontroller using **STM32CubeIDE** and the **STM32 HAL Library**. The repository covers interrupt-driven serial/sensor telemetry and DMA-assisted analog-to-PWM actuator control.

---

## Repository Structure

```text
stm32-hal-peripheral-labs/
├── 01-uart-i2c-telemetry/
│   ├── main.c                # Interrupt-driven UART command parser & I2C sensor telemetry framing
│   └── uart-i2c.png          # STM32CubeMX pinout configuration (USART1 & I2C1)
├── 02-adc-dma-servo-pwm/
│   ├── main.c                # Continuous ADC with DMA transfer mapped to 50Hz TIM1 servo PWM
│   └── adc-dma-pwm.png       # STM32CubeMX pinout configuration (ADC1_IN0 & TIM1_CH1)
└── README.md                 # Project documentation
```

---

## Module Details & Pinout Diagrams

### 1. Interrupt-Driven UART–I2C Telemetry Bridge (`01-uart-i2c-telemetry/`)
* **Peripherals:** `USART1` (`PA9` TX, `PA10` RX @ 115200 baud), `I2C1` (`PB6` SCL, `PB7` SDA @ 100 kHz).
* **Architecture:** Uses non-blocking byte reception (`HAL_UART_Receive_IT`) to validate incoming command headers (`'x'`), reads 16-bit and 8-bit sensor registers over `I2C1`, and packs a 4-byte MSB/LSB telemetry frame (`[Header, Temp_MSB, Temp_LSB, Battery]`).

![UART-I2C Pinout](01-uart-i2c-telemetry/uart-i2c.png)

---

### 2. DMA-Driven Potentiometer ADC to 50Hz Servo PWM (`02-adc-dma-servo-pwm/`)
* **Peripherals:** `ADC1` Channel 0 (`PA0`) with `DMA1` Channel 1 circular/continuous transfer, `TIM1` Channel 1 (`PA8` PWM), and `PC13` status indicator.
* **Architecture:** Offloads 12-bit analog sampling (`0–4095`) to memory via DMA without CPU overhead, scales the reading to 8-bit resolution (`0–255`), and modulates `TIM1` compare registers (`1000–2000 µs` pulse width at `50 Hz`) for robotic joint servo positioning.

![ADC-DMA-PWM Pinout](02-adc-dma-servo-pwm/adc-dma-pwm.png)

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
