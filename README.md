# Hi, I'm Dohoon Kim.

**English** | [한국어](README.ko.md)

### Aspiring Embedded Firmware / BSP Engineer

I aim to become a semiconductor firmware engineer who improves system reliability through careful investigation and verification. I enjoy tracing problems across hardware and software, reading source code and datasheets, and testing hypotheses through measurements on real hardware.

## Featured projects

### [U-Boot Boot Time Optimization](https://github.com/qwerasdfuiop/uboot-optimization)

- Traced a Bootstage measurement error to timer reinitialization after relocation using GDB, OpenOCD, and JTAG.
- Profiled initialization functions and identified a 400 ms timeout associated with raw NAND, which is not populated on the BeagleBone Black Rev C.
- Disabled `CONFIG_CMD_NAND` to remove unnecessary NAND initialization and verified the effect over five boots per configuration. Mean time to `main_loop` changed from 753.2 ms to 350.2 ms.

**Stack:** C · U-Boot · Buildroot · TI AM3358 · GDB · OpenOCD · JTAG

[Technical investigation](https://github.com/qwerasdfuiop/uboot-optimization/blob/main/docs/en/bootstage-analysis.md) · [NAND analysis](https://github.com/qwerasdfuiop/uboot-optimization/blob/main/docs/en/nand-analysis.md) · [Benchmark](https://github.com/qwerasdfuiop/uboot-optimization/blob/main/docs/en/benchmark.md)

### [STM32 FreeRTOS RC Car](https://github.com/qwerasdfuiop/rc_car)

- Migrated a superloop implementation to FreeRTOS and separated control, reception, rollover detection, and display tasks.
- Designed communication fail-safe and rollover protection, copied received iBus frames into a queue, and implemented startup I2C bus recovery.
- Compared polling, interrupt, and DMA methods for a six-byte MPU6050 read using SEGGER SystemView and investigated HAL transfer overhead.

**Stack:** C · STM32F446RE · FreeRTOS · UART · I2C · SPI · ADC/DMA · PWM · SystemView

[Measurement data and analysis](https://github.com/qwerasdfuiop/rc_car/tree/main/measurements/i2c) · [Driving demo](https://youtu.be/-2_4NrNCeEc) · [Rollover demo](https://www.youtube.com/watch?v=I-h8Pc95VRc)

### [CAN/UDS ECU Diagnostic Firmware](https://github.com/qwerasdfuiop/comento)

- Built on bootcamp-provided code and migrated a superloop to FreeRTOS tasks with mutexes and DMA completion semaphores.
- Worked with MP5475 PMIC and 25LC256 EEPROM device-control logic based on peripheral datasheets.
- Implemented selected UDS DTC read/clear functionality and wrote white-box and black-box tests for fault decoding and expected diagnostic responses.

**Stack:** C · STM32F413 · FreeRTOS · CAN · UDS · I2C · SPI

## Technical skills

| Area | Experience |
| --- | --- |
| Programming | C, C++, Python, shell scripting |
| MCU and RTOS | STM32, ARM Cortex-M, FreeRTOS, CMSIS-RTOS2, HAL/LL |
| Peripheral interfaces | UART, I2C, SPI, CAN, PWM, ADC, DMA |
| Embedded Linux / BSP | BeagleBone Black, ARM Cortex-A8, U-Boot, Buildroot, Linux |
| Debugging and verification | GDB, OpenOCD, JTAG, SEGGER SystemView, datasheet and TRM analysis |
| Development tools | STM32CubeIDE, STM32CubeMX, Git, GCC, Make |

## Career interests

Embedded firmware development · Board support packages (BSP) · Semiconductor firmware · Hardware/software integration and debugging
