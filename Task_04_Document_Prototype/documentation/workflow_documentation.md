# Original-to-Output Workflow Documentation

## 1. Purpose

This document explains how the supplied sensor input data is processed into firmware monitoring results.

## 2. Input Files

The prototype uses the following input files:

- `mock-input.json` – Synthetic sensor records supplied for Task 4.
- `data-dictionary (2).csv` – Defines the sensor data fields.
- `validation-template (2).csv` – Used to record validation cases.
- `task3_baseline_firmware_result.csv` – Baseline output from the previously completed Task 3.

## 3. Input Data Structure

The sensor input contains six fields:

| Field | Description |
|---|---|
| sample_id | Unique sample identification |
| timestamp | Date and time of the reading |
| sensor | Sensor category |
| value | Recorded sensor value |
| threshold | Configured threshold |
| status | Input status |

## 4. Processing Workflow

1. Start with the original synthetic sensor input.
2. Identify the sensor type and corresponding reading.
3. Validate the required fields and numeric values.
4. Compare sensor readings against configured thresholds.
5. Classify readings as NORMAL or ALERT.
6. Store the processed results in a CSV output file.

## 5. Expected Output

The monitoring output contains the original sensor information along with the firmware monitoring state.

- NORMAL: Reading is below the configured threshold.
- ALERT: Reading is equal to or above the configured threshold.
- Invalid records: Records failing validation are rejected.

## 6. Assumptions

- The supplied data is synthetic.
- Sensor values and thresholds use the same scale for comparison.
- The threshold is treated as an ALERT boundary.
- The baseline output is retained for reference.
- The architecture described in this project is a proposed virtual design.

## 7. Limitations

- No physical sensor measurements are performed.
- No new firmware execution is claimed for Task 4.
- The workflow describes the intended processing sequence based on the previous task implementation.
- Actual hardware integration requires further testing.

## 8. Conclusion

This workflow documents the path from original sensor input to monitoring output and provides traceability between the previous firmware implementation and the proposed prototype architecture.