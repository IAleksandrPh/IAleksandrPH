<div align="center">

<img src="banner.svg" width="100%" alt="Aleksandr Ivanov — Embedded Systems and Electronic Equipment Development"/>

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-IAleksandrPh-14243A?style=for-the-badge&logo=github&logoColor=white)](https://github.com/IAleksandrPh)
[![Focus](https://img.shields.io/badge/FOCUS-EMBEDDED%20%2B%20ELECTRONICS-087E9B?style=for-the-badge)](#engineering-focus)
[![Education](https://img.shields.io/badge/MTUCI-ENGINEERING-183B63?style=for-the-badge)](https://www.mtuci.ru/)

</div>

---

## `01 / PROFILE`

I am an engineering student at **MTUCI**, focused on the development of embedded systems and electronic equipment.

My interests bring together two complementary areas:

- **Embedded firmware:** low-level programming, STM32 microcontrollers, peripheral drivers and firmware architecture.
- **Electronics & electrical engineering:** circuit analysis, electronic components, signal processing and the principles behind real-world equipment.

I am especially interested in the point where these disciplines meet: **designing devices in which hardware and firmware are developed as parts of one system.**

## `02 / ENGINEERING FOCUS`

<table>
  <tr>
    <td width="50%" valign="top">

### <img src="https://img.shields.io/badge/01-EMBEDDED-0878C9?style=flat-square" alt="01 Embedded"/>

**STM32 & Firmware Development**

Developing low-level software and learning how microcontrollers interact with peripheral hardware.

- STM32 / ARM Cortex-M
- Embedded C
- Bare-metal development
- CMSIS and register-level programming
- GPIO, USART and SysTick
- Interrupt-driven communication
- Peripheral drivers
- I2C / SPI — currently exploring

    </td>
    <td width="50%" valign="top">

### <img src="https://img.shields.io/badge/02-ELECTRONICS-078B83?style=flat-square" alt="02 Electronics"/>

**Electrical Engineering & Equipment**

Understanding, analysing and designing the electronic hardware that embedded systems depend on.

- Electrical circuit analysis
- Analog and digital electronics
- Electronic components and circuit behaviour
- Filter theory and frequency response
- Circuit design and hardware principles
- Signal processing
- Electronic equipment development

    </td>
  </tr>
</table>

<div align="center">

<img src="https://img.shields.io/badge/HARDWARE-1B3B5D?style=for-the-badge" alt="Hardware"/>
<img src="https://img.shields.io/badge/＋-0B223A?style=for-the-badge" alt="plus"/>
<img src="https://img.shields.io/badge/FIRMWARE-087E9B?style=for-the-badge" alt="Firmware"/>
<br/>
**INTEGRATED ELECTRONIC SYSTEMS**
<br/>
<sub>From circuit-level understanding to microcontroller firmware and functional devices.</sub>

</div>

## `03 / FEATURED PROJECTS`

<table width="100%">
  <tr>
    <td width="50%" valign="top">

### <img src="https://img.shields.io/badge/EMBEDDED-0878C9?style=flat-square" alt="Embedded"/> 

#### STM32F103 Bare-Metal Driver

A register-level firmware project for the STM32F103RB.

- System clock configuration using PLL
- GPIO and USART2 drivers
- SysTick timebase
- Interrupt-driven UART reception
- Ring Buffer for ISR-to-main data transfer
- Startup and linker configuration

**Stack:** `C` `STM32` `CMSIS` `CMake` `ARM GCC`

[**→ Open repository**](https://github.com/IAleksandrPh/STM32F103-BareMetal-Driver)

    </td>
    <td width="50%" valign="top">

### <img src="https://img.shields.io/badge/HARDWARE%20%2B%20FIRMWARE-078B83?style=flat-square" alt="Hardware and Firmware"/>

#### STM32F103RB Meteostation

A personal embedded-device project built around the STM32F103RB.

**Planned hardware integration:**
- BME280 environmental sensor
- OLED display
- I2C communication
- Firmware modules for external devices

**Focus:** hardware/software integration and project architecture.

[**→ Open repository**](https://github.com/IAleksandrPh/STM32F103RB-Meteostation)

    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">

### <img src="https://img.shields.io/badge/EMBEDDED-0878C9?style=flat-square" alt="Embedded"/>

#### STM32F103RB Template Repository

A reusable project structure for STM32F103RB development.

- CMake-based project organisation
- CMSIS and startup files
- Linker configuration
- Separation of application and driver layers

[**→ Open repository**](https://github.com/IAleksandrPh/stm32f103rb-TemplateRepository)

    </td>
    <td width="50%" valign="top">

### <img src="https://img.shields.io/badge/EMBEDDED-0878C9?style=flat-square" alt="Embedded"/>

#### STM32 Peripheral & Clock Experiments

A collection of focused exercises exploring STM32 hardware.

- [STM32 UART Using](https://github.com/IAleksandrPh/STM32-UART-Using)
- [STM32 PLL Registers](https://github.com/IAleksandrPh/STM32-PLL-Registers)
- [STM32 Blink Registers](https://github.com/IAleksandrPh/STM32-Blink-Registers)

**Focus:** UART communication, clock configuration and GPIO register programming.

    </td>
  </tr>
</table>

## `04 / TECHNICAL TOOLKIT`

**Embedded development**

![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![STM32](https://img.shields.io/badge/STM32-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white)
![ARM](https://img.shields.io/badge/ARM_Cortex--M-0091BD?style=flat-square)
![CMSIS](https://img.shields.io/badge/CMSIS-315A83?style=flat-square)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)
![GCC](https://img.shields.io/badge/ARM_GNU_Toolchain-5A5A5A?style=flat-square)
![OpenOCD](https://img.shields.io/badge/OpenOCD-34495E?style=flat-square)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

**Electronics & equipment**

![Circuit Analysis](https://img.shields.io/badge/Circuit_Analysis-087E83?style=flat-square)
![Analog Electronics](https://img.shields.io/badge/Analog_Electronics-087E83?style=flat-square)
![Digital Electronics](https://img.shields.io/badge/Digital_Electronics-087E83?style=flat-square)
![Signal Processing](https://img.shields.io/badge/Signal_Processing-087E83?style=flat-square)
![Hardware Design](https://img.shields.io/badge/Hardware_Design-087E83?style=flat-square)

## `05 / CURRENT DEVELOPMENT`

| Area | Current direction |
|:--|:--|
| Firmware | I2C, SPI and reusable peripheral drivers |
| Embedded architecture | Modular firmware and hardware abstraction |
| Electronics | Circuit analysis, filter design and electronic components |
| Integration | Connecting sensors, displays and MCU firmware |

## `06 / APPROACH`

<div align="center">

**UNDERSTAND THE CIRCUIT. DESIGN THE HARDWARE. BUILD THE FIRMWARE.**

<sub>Engineering electronic systems from the hardware up.</sub>

</div>

---

<div align="center">
  <sub> Aleksandr Ivanov · Embedded Systems & Electronic Equipment Development </sub>
</div>
