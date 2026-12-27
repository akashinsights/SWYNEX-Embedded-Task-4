# Swynex Internship – Task 4: Document Prototype

## 1. Project Overview

This project documents a proposed virtual sensor monitoring prototype using an STM32 Blue Pill (STM32F103C8) microcontroller.

Three potentiometers are used as simulated analog inputs representing voltage, current, and temperature sensor outputs.

This project focuses on prototype architecture, virtual wiring documentation, workflow, validation evidence, and system limitations.

## 2. Tools and Technologies

- STM32 Blue Pill (STM32F103C8)
- Wokwi – Virtual circuit setup
- C programming – Previous firmware implementation
- CSV and JSON – Sensor input and output data
- Markdown – Project documentation

## 3. Project Structure

```text
Task_04_Document_Prototype/
│
├── input/
│   ├── mock-input.json
│   ├── data-dictionary (2).csv
│   ├── validation-template (2).csv
│   └── task3_baseline_firmware_result.csv
│
├── documentation/
│   ├── prototype_architecture.md
│   └── workflow_documentation.md
│
├── evidence/
│   ├── T01_Normal_Output.PNG
│   ├── T02_Output.png
│   └── T03_Output.png
│
├── reports/
│   └── validation_report.md
│
└── README.md
```

## 4. Virtual Wiring

| Component | STM32 Connection |
|---|---|
| Voltage simulation | PA0 |
| Current simulation | PA1 |
| Temperature simulation | PA2 |
| Power supply | 3.3V |
| Ground | Common GND |

The potentiometers provide simulated analog signals. They do not represent actual sensor measurements.

## 5. Workflow

1. Identify the original sensor input data.
2. Review the data dictionary.
3. Validate input fields and numeric values.
4. Apply threshold monitoring logic.
5. Classify readings as NORMAL or ALERT.
6. Review the previous firmware output.
7. Document the prototype architecture and validation evidence.

## 6. Validation

Three validation cases are documented using evidence from Task 3:

- T01 – Normal input.
- T02 – Missing or empty input.
- T03 – Constraint violation.

Refer to `reports/validation_report.md` for expected and observed results.

## 7. Assumptions

- All practice data is synthetic.
- ADC reference voltage is assumed to be 3.3V.
- ADC resolution is assumed to be 12-bit.
- Threshold comparison uses the rule value >= threshold for ALERT.
- Potentiometers represent simulated sensor outputs.

## 8. Limitations

- No physical hardware deployment was performed.
- No actual voltage, current, or temperature sensors were connected.
- The Wokwi firmware simulation was not completed.
- ADC readings from the three channels have not been verified.
- Sensor calibration and signal conditioning are outside the current scope.

## 9. Reproducibility

A reviewer can:

1. Open the supplied synthetic input files.
2. Review the data dictionary and validation template.
3. Inspect the previous Task 3 baseline output.
4. Read the prototype architecture and workflow documents.
5. Review the three validation screenshots and validation report.

## 10. Conclusion

This prototype documentation describes a proposed STM32-based sensor monitoring architecture and its intended workflow.

It establishes a foundation for future firmware simulation, physical sensor integration, and hardware validation.