# AC_Current_Meater
# AC Current Measurement using STM32G030K8T6

## Overview

This project measures **AC Current** using a **Current Transformer (CT)** and the **STM32G030K8T6** microcontroller. The analog signal from the CT is sampled using the ADC, and the firmware calculates **RMS Current**, **Peak Current**, and **Peak-to-Peak Current**. The measured values are available through a UART command interface.

---

## Features

- AC Current Measurement
- RMS Current Calculation
- Peak Current Calculation
- Peak-to-Peak Current Calculation
- UART Command Interface
- 12-bit ADC Sampling
- Noise Filtering
- Offset Compensation

---

## Hardware Used

- STM32G030K8T6
- Current Transformer (CT)
- 100Ω Burden Resistor
- 10kΩ + 10kΩ Voltage Divider
- 10µF Filter Capacitor
- USB to TTL Converter

---

## Pin Configuration

| Peripheral | STM32 Pin |
|------------|-----------|
| ADC Input | PA0 |
| USART1_TX | PA9 |
| USART1_RX | PA10 |

---

## Circuit

```
                  +3.3V
                    |
                  10kΩ
                    |
                    +-----------------------> PA0 (ADC)
                    |
                  10kΩ
                    |
                   GND


        Current Transformer
           Secondary Output
               │      │
               │      │
             100Ω Burden
               │      │
               └──────┘

PA0
 │
10µF
 │
GND
```

---

## UART Configuration

| Parameter | Value |
|-----------|-------|
| UART | USART1 |
| Baud Rate | 115200 |
| Data Bits | 8 |
| Parity | None |
| Stop Bits | 1 |
| Flow Control | None |

---

## Supported Commands

| Command | Description |
|----------|-------------|
| `IRMS` | Display RMS Current |
| `IPEAK` | Display Peak Current |
| `IPP` | Display Peak-to-Peak Current |
| `ALL` | Display All Current Values |

---

## Example

### Command

```
IRMS
```

### Response

```
RESPONSE :
{
   IRMS : 1.312 A
}
```

### Command

```
ALL
```

### Response

```
RESPONSE :
{
   IRMS  : 1.312 A
   IPEAK : 1.855 A
   IPP   : 3.710 A
}
```

---

## Working Principle

1. The Current Transformer senses the AC current.
2. The burden resistor converts the CT output current into a voltage.
3. The voltage divider biases the signal for ADC measurement.
4. STM32 samples the signal using ADC.
5. Firmware calculates RMS, Peak, and Peak-to-Peak current.
6. Measured values are transmitted over UART based on the received command.

---

## Author

**Monika Kumari**  
Embedded Systems 
