# Task 4 – Prototype Validation Report

## 1. Objective

This report documents three validation scenarios using the sensor monitoring implementation completed in Task 3.

The screenshots are reused from Task 3 as supporting evidence. They are not claimed as new Task 4 simulation results.

## 2. Test Case T01 – Normal Input

**Input condition:** All 24 sensor records contain valid data.

**Expected result:**
- All 24 records should be processed.
- Valid readings should be classified according to their thresholds.

**Observed result:**
- 24 records processed successfully.
- Firmware states were generated.

**Evidence:** `T01_Normal_Output.PNG`

**Status:** PASS

## 3. Test Case T02 – Missing or Empty Input

**Input condition:** One record contains an empty value field.

**Expected result:**
- The invalid record should be rejected.
- Remaining valid records should be processed.

**Observed result:**
- One invalid record rejected.
- 23 valid records processed.

**Evidence:** `T02_Output.png`

**Status:** PASS

## 4. Test Case T03 – Constraint Violation

**Input condition:** One record contains a negative sensor value (-10).

**Expected result:**
- The negative value should be rejected.
- Remaining valid records should be processed.

**Observed result:**
- The invalid record was rejected.
- 23 valid records processed.

**Evidence:** `T03_Output.png`

**Status:** PASS

## 5. Validation Summary

| Test Case | Expected Result | Observed Result | Status |
|---|---|---|---|
| T01 – Normal | 24 valid records | 24 processed | PASS |
| T02 – Missing | 1 rejected, 23 processed | 1 rejected, 23 processed | PASS |
| T03 – Constraint | 1 rejected, 23 processed | 1 rejected, 23 processed | PASS |

## 6. Conclusion

All three documented validation scenarios behaved as expected in the previous Task 3 implementation.

The evidence supports the input validation and threshold monitoring workflow. Task 4 focuses on documenting the proposed virtual prototype architecture and its limitations.

No physical hardware testing or new Task 4 firmware simulation is claimed.