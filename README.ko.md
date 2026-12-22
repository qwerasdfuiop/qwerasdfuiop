# 안녕하세요, 김도훈입니다.

[English](README.md) | **한국어**

### 임베디드 펌웨어 / BSP 개발자 지망생

문제를 집요하게 분석하고 검증하여 시스템의 신뢰성을 높이는 반도체 펌웨어 개발 전문가로 성장하고자 합니다. 하드웨어와 소프트웨어의 경계에서 발생하는 문제를 추적하고, 소스 코드와 데이터시트 분석을 통해 세운 가설을 실제 보드에서 계측하고 검증하는 과정에 관심이 있습니다.

## 대표 프로젝트

### [U-Boot 부팅 시간 최적화](https://github.com/qwerasdfuiop/uboot-optimization)

- GDB, OpenOCD 및 JTAG를 활용하여 리로케이션 이후 타이머 재초기화로 인한 Bootstage 계측 오류의 원인을 추적했습니다.
- 초기화 함수별 소요 시간을 계측하여 BeagleBone Black Rev C에 실장되지 않은 Raw NAND와 관련된 400 ms 타임아웃을 식별했습니다.
- `CONFIG_CMD_NAND`를 비활성화하여 불필요한 NAND 초기화를 제거하고 설정별 5회씩 부팅하여 효과를 검증했습니다. `main_loop` 도달 평균 시간은 753.2 ms에서 350.2 ms로 바뀌었습니다.

**기술:** C · U-Boot · Buildroot · TI AM3358 · GDB · OpenOCD · JTAG

[Bootstage 분석](https://github.com/qwerasdfuiop/uboot-optimization/blob/main/docs/bootstage-analysis.md) · [NAND 분석](https://github.com/qwerasdfuiop/uboot-optimization/blob/main/docs/nand-analysis.md) · [성능 검증](https://github.com/qwerasdfuiop/uboot-optimization/blob/main/docs/benchmark.md)

### [STM32 FreeRTOS RC Car](https://github.com/qwerasdfuiop/rc_car)

- 슈퍼루프 구조를 FreeRTOS로 전환하여 제어, 수신, 전복 감지, 표시 태스크를 분리했습니다.
- 통신 Fail-safe 및 전복 보호 로직, 수신 iBus 프레임의 큐 복사, 초기화 시 I2C 버스 복구 로직을 구현했습니다.
- SEGGER SystemView로 MPU6050의 6바이트 읽기에 대한 Polling, Interrupt, DMA 방식을 비교하고 HAL 전송 과정의 오버헤드를 분석했습니다.

**기술:** C · STM32F446RE · FreeRTOS · UART · I2C · SPI · ADC/DMA · PWM · SystemView

[측정 자료 및 분석](https://github.com/qwerasdfuiop/rc_car/tree/main/measurements/i2c) · [주행 영상](https://youtu.be/-2_4NrNCeEc) · [전복 시연](https://www.youtube.com/watch?v=I-h8Pc95VRc)

### [CAN/UDS ECU 고장 진단 펌웨어](https://github.com/qwerasdfuiop/comento)

- 교육 제공 코드를 기반으로 슈퍼루프를 FreeRTOS 태스크로 전환하고 뮤텍스와 DMA 완료 세마포어를 적용했습니다.
- MP5475 PMIC 및 25LC256 EEPROM 데이터시트를 기반으로 장치 제어 로직을 개발했습니다.
- UDS의 일부 DTC 조회·삭제 기능을 구현하고 고장 정보 해석 및 예상 진단 응답을 검증하는 White-box, Black-box 테스트 코드를 작성했습니다.

**기술:** C · STM32F413 · FreeRTOS · CAN · UDS · I2C · SPI

## 기술 역량

| 분야 | 경험 및 활용 기술 |
| --- | --- |
| 프로그래밍 | C, C++, Python, Shell 스크립트 |
| MCU 및 RTOS | STM32, ARM Cortex-M, FreeRTOS, CMSIS-RTOS2, HAL/LL |
| 주변장치 인터페이스 | UART, I2C, SPI, CAN, PWM, ADC, DMA |
| 임베디드 리눅스 / BSP | BeagleBone Black, ARM Cortex-A8, U-Boot, Buildroot, Linux |
| 디버깅 및 검증 | GDB, OpenOCD, JTAG, SEGGER SystemView, 데이터시트 및 TRM 분석 |
| 개발 도구 | STM32CubeIDE, STM32CubeMX, Git, GCC, Make |

## 관심 직무

임베디드 펌웨어 개발 · BSP 개발 · 반도체 펌웨어 · 하드웨어/소프트웨어 통합 및 디버깅
