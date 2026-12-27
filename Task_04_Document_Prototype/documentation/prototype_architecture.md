# Prototype Architecture – Simulated Sensor Monitoring System

## 1. Project Overview

This prototype demonstrates a simulated sensor monitoring system using an STM32 Blue Pill (STM32F103C8) microcontroller.

Three potentiometers are used to generate variable analog input signals representing voltage, current, and temperature sensor outputs.

This is a virtual prototype only. No physical sensors or hardware deployment are involved.

## 2. System Architecture

```text
Simulated Sensor Inputs
       |
       |-- Voltage Input (Potentiometer 1)
       |-- Current Input (Potentiometer 2)
       |-- Temperature Input (Potentiometer 3)
       |
       v
STM32 Blue Pill
       |
       v
Analog-to-Digital Converter (ADC)
       |
       v
Threshold Monitoring Logic
       |
       v
NORMAL / ALERT Status
```

## 3. Virtual Wiring Connections

| Component | Connection |
|---|---|
| Potentiometer 1 signal | PA0 |
| Potentiometer 2 signal | PA1 |
| Potentiometer 3 signal | PA2 |
| All potentiometer VCC pins | 3.3V |
| All potentiometer GND pins | Common GND |

## 4. ADC Configuration

- Microcontroller: STM32F103C8
- ADC resolution: 12-bit
- Reference voltage assumption: 3.3V
- ADC input range: 0V to 3.3V
- ADC output range: 0 to 4095

ADC conversion formula:

ADC Value = (Input Voltage / 3.3) × 4095

## 5. Operating Workflow

1. Potentiometers generate variable analog signals.
2. STM32 ADC channels receive the analog inputs.
3. ADC converts analog signals into digital values.
4. Firmware monitoring logic compares readings against configured thresholds.
5. The system identifies NORMAL or ALERT status.

## 6. Limitations

- Potentiometers represent simulated sensor outputs, not actual sensor measurements.
- No physical sensor modules are connected.
- No real-world voltage or current measurement is performed.
- Sensor calibration and signal conditioning are not implemented.
- The prototype has not been physically deployed or tested on hardware.
- Firmware simulation and ADC readings are not yet demonstrated in this prototype.

## 7. Conclusion

The proposed virtual architecture demonstrates how multiple analog sensor inputs can be connected to an STM32-based monitoring system. It provides a foundation for future physical implementation and firmware testing.