<div align="center">

<img src="banner.svg" width="100%" alt="Aleksandr Ivanov — Embedded Systems and Electronic Equipment Development"/>

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-IAleksandrPh-14243A?style=for-the-badge&logo=github&logoColor=white)](https://github.com/IAleksandrPh)
[![Focus](https://img.shields.io/badge/FOCUS-EMBEDDED%20%2B%20ELECTRONICS-087E9B?style=for-the-badge)](#engineering-focus)
[![Education](https://img.shields.io/badge/MTUCI-ENGINEERING-183B63?style=for-the-badge)](https://www.mtuci.ru/)

</div>

---

## `01 / PROFILE`

I am an engineering student at **MTUCI**, interested in embedded systems and electronic equipment development.

My interests combine two complementary areas:

- **Embedded firmware:** low-level programming, STM32 microcontrollers, peripheral drivers, and firmware architecture.
- **Electronics and electrical engineering:** circuit analysis, electronic components, signal processing, and the principles behind real-world electronic equipment.

I am particularly interested in developing complete devices in which **hardware and firmware are designed as parts of one integrated system**.

<a id="engineering-focus"></a>

## `02 / ENGINEERING FOCUS`

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>
        <img src="https://img.shields.io/badge/01-EMBEDDED-0878C9?style=flat-square" alt="01 Embedded"/>
      </h3>

      <h3>STM32 &amp; Firmware Development</h3>

      <p>Learning to develop low-level firmware and understand how microcontrollers interact with peripheral hardware.</p>

      <ul>
        <li>STM32 / ARM Cortex-M</li>
        <li>Embedded C</li>
        <li>Bare-metal development</li>
        <li>CMSIS and direct register access</li>
        <li>GPIO, USART, and SysTick</li>
        <li>Interrupt-driven communication</li>
        <li>Peripheral driver development</li>
        <li>I2C / SPI — currently learning</li>
      </ul>
    </td>

    <td width="50%" valign="top">
      <h3>
        <img src="https://img.shields.io/badge/02-ELECTRONICS-078B83?style=flat-square" alt="02 Electronics"/>
      </h3>

      <h3>Electronics &amp; Electrical Engineering</h3>

      <p>Studying the electronic principles behind embedded devices and learning to analyse circuits and signals.</p>

      <ul>
        <li>Electrical circuit analysis</li>
        <li>Analog and digital electronics</li>
        <li>Passive and semiconductor components</li>
        <li>Filter theory and frequency response</li>
        <li>Fundamentals of circuit design</li>
        <li>Signal processing fundamentals</li>
        <li>Electronic equipment development</li>
      </ul>
    </td>
  </tr>
</table>

<div align="center">

<img src="https://img.shields.io/badge/HARDWARE-1B3B5D?style=for-the-badge" alt="Hardware"/>
<img src="https://img.shields.io/badge/%2B-0B223A?style=for-the-badge" alt="Plus"/>
<img src="https://img.shields.io/badge/FIRMWARE-087E9B?style=for-the-badge" alt="Firmware"/>

<br/>

<strong>INTEGRATED ELECTRONIC SYSTEMS</strong>

<br/>

<sub>From circuit-level understanding to microcontroller firmware and functional devices.</sub>

</div>

## `03 / FEATURED PROJECTS`

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>
        <img src="https://img.shields.io/badge/EMBEDDED-0878C9?style=flat-square" alt="Embedded"/>
      </h3>

      <h3>STM32F103 Bare-Metal Driver</h3>

      <p>A register-level firmware project for the STM32F103RB, developed without HAL or vendor middleware.</p>

      <ul>
        <li>System clock configuration: 8 MHz HSE with PLL ×9 to 72 MHz</li>
        <li>GPIO and USART2 drivers</li>
        <li>SysTick 1 ms time base</li>
        <li>Interrupt-driven UART reception</li>
        <li>Single-producer/single-consumer ring buffer for ISR-to-main data transfer</li>
        <li>Startup code and linker configuration</li>
      </ul>

      <p><strong>Stack:</strong> <code>C</code> <code>STM32</code> <code>CMSIS</code> <code>CMake</code> <code>ARM GNU Toolchain</code> <code>OpenOCD</code></p>

      <p><a href="https://github.com/IAleksandrPh/STM32F103-BareMetal-Driver"><strong>→ Open repository</strong></a></p>
    </td>

    <td width="50%" valign="top">
      <h3>
        <img src="https://img.shields.io/badge/IN%20PROGRESS-BA7A22?style=flat-square" alt="In progress"/>
      </h3>

      <h3>STM32F103RB Meteostation</h3>

      <p>An in-progress personal project to build an environmental monitoring device based on the STM32F103RB.</p>

      <p><strong>Planned hardware integration:</strong></p>

      <ul>
        <li>BME280 environmental sensor</li>
        <li>OLED display</li>
        <li>I2C communication</li>
        <li>Modular drivers for external devices</li>
      </ul>

      <p><strong>Current stage:</strong> initial project structure. Hardware bring-up, sensor communication, and display support are planned.</p>

      <p><a href="https://github.com/IAleksandrPh/STM32F103RB-Meteostation"><strong>→ Open repository</strong></a></p>
    </td>
  </tr>

  <tr>
    <td width="50%" valign="top">
      <h3>
        <img src="https://img.shields.io/badge/EMBEDDED-0878C9?style=flat-square" alt="Embedded"/>
      </h3>

      <h3>STM32F103RB Template Repository</h3>

      <p>A reusable starting point for STM32F103RB firmware projects.</p>

      <ul>
        <li>CMake-based project structure</li>
        <li>Startup code and linker configuration</li>
        <li>Separate Application, Core, and Drivers directories</li>
        <li>A dedicated structure for external-device modules</li>
      </ul>

      <p><a href="https://github.com/IAleksandrPh/stm32f103rb-TemplateRepository"><strong>→ Open repository</strong></a></p>
    </td>

    <td width="50%" valign="top">
      <h3>
        <img src="https://img.shields.io/badge/EMBEDDED-0878C9?style=flat-square" alt="Embedded"/>
      </h3>

      <h3>STM32 Peripheral &amp; Clock Experiments</h3>

      <p>A collection of focused exercises exploring STM32 peripherals and low-level configuration.</p>

      <ul>
        <li><a href="https://github.com/IAleksandrPh/STM32-UART-Using">STM32 UART Using</a></li>
        <li><a href="https://github.com/IAleksandrPh/STM32-PLL-Registers">STM32 PLL Registers</a></li>
        <li><a href="https://github.com/IAleksandrPh/STM32-Blink-Registers">STM32 Blink Registers</a></li>
      </ul>

      <p><strong>Focus:</strong> UART communication, clock configuration, and GPIO register programming.</p>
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

**Electronics &amp; electrical engineering**

![Circuit Analysis](https://img.shields.io/badge/Circuit_Analysis-087E83?style=flat-square)
![Analog Electronics](https://img.shields.io/badge/Analog_Electronics-087E83?style=flat-square)
![Digital Electronics](https://img.shields.io/badge/Digital_Electronics-087E83?style=flat-square)
![Electronic Components](https://img.shields.io/badge/Electronic_Components-087E83?style=flat-square)
![Filter Theory](https://img.shields.io/badge/Filter_Theory-087E83?style=flat-square)
![Signal Processing](https://img.shields.io/badge/Signal_Processing-087E83?style=flat-square)
![Circuit Design](https://img.shields.io/badge/Circuit_Design-087E83?style=flat-square)

## `05 / CURRENT DEVELOPMENT`

<table width="100%">
  <tr>
    <th align="left">Area</th>
    <th align="left">Current direction</th>
  </tr>
  <tr>
    <td>Firmware</td>
    <td>Learning I2C and SPI; developing reusable peripheral drivers</td>
  </tr>
  <tr>
    <td>Embedded architecture</td>
    <td>Modular firmware, driver interfaces, and separation of application and hardware layers</td>
  </tr>
  <tr>
    <td>Electronics</td>
    <td>Circuit analysis, passive filter design, and frequency response</td>
  </tr>
  <tr>
    <td>Device integration</td>
    <td>Preparing to connect sensors and displays to an STM32-based system</td>
  </tr>
</table>

## `06 / APPROACH`

<div align="center">

<strong>UNDERSTAND THE CIRCUIT. DESIGN THE HARDWARE. BUILD THE FIRMWARE.</strong>

<br/>

<sub>Engineering electronic systems from the hardware up.</sub>

</div>

---

<div align="center">
  <sub>Aleksandr Ivanov · Embedded Systems &amp; Electronic Equipment Development</sub>
</div>
