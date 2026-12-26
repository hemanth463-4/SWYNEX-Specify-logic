# SWYNEX VLSI DESIGN INTERNSHIP
## Task 01 – Specify Logic

### 1. Project Introduction
This project is a simulated digital controller developed as part of the SWYNEX Technologies VLSI Design Internship.

The main objective is to specify the digital logic using the supplied practice data and prepare a truth table with validation results.

### 2. Project Objective
- Understand the given digital input signals.
- Derive the Boolean logic expression.
- Prepare a complete truth table.
- Document clock and reset assumptions.
- Perform three validation tests.
- Verify expected and observed results.

### 3. Input Data Description

The project uses the supplied practice-data.csv file containing 16 records and 6 fields.

| Input field | Description |
|---|---|
| case_id | Test case identifier |
| reset | Reset signal |
| enable | Enable signal |
| input_a | First digital input |
| input_b | Second digital input |
| expected_output | Expected controller output |

All logic inputs are expected to contain binary values (0 or 1).

### 4. Boolean Logic

The derived Boolean expression is:

**Y = NOT(Reset) AND Enable AND Input_A AND Input_B**

The output becomes HIGH (1) only when:
- Reset = 0
- Enable = 1
- Input A = 1
- Input B = 1

For all other valid binary input combinations, the output is LOW (0).

### 5. Clock and Reset Assumptions

The supplied dataset does not contain a clock signal. The following assumptions are used for a possible clocked implementation:

1. The clock is positive-edge triggered.
2. Reset is active-high.
3. Reset is synchronous.
4. When reset is HIGH at the rising clock edge, the output becomes 0.
5. When reset is LOW, the output captures the AND operation of Enable, Input A and Input B.
6. The output remains unchanged between rising clock edges.

These are documented design assumptions and are not timing properties specified by the original dataset.

### 6. Validation and Testing

Three validation tests were performed using Microsoft Excel.

**Test 1 – Normal Input**
- Reset = 0
- Enable = 1
- Input A = 1
- Input B = 1
- Expected output = 1
- Observed output = 1
- Result = PASS

**Test 2 – Missing Input**
- Input B is left empty.
- Expected result = INVALID - MISSING INPUT.
- Observed result = INVALID - MISSING INPUT.
- Result = PASS.

**Test 3 – Constraint Violation**
- Input A = 2.
- Only binary values 0 and 1 are permitted.
- Expected result = INVALID - OUT OF RANGE.
- Observed result = INVALID - OUT OF RANGE.
- Result = PASS.

### 7. Tools Used
- Microsoft Excel – Input data analysis, truth table preparation and validation.
- Windows Notepad – Project documentation.
- GitHub – Project file storage and submission.

### 8. Assumptions and Limitations

- The project uses fictional practice data.
- Reset is treated as an active-high signal.
- The clock behaviour is an explicitly documented assumption.
- Only binary values 0 and 1 are accepted for digital inputs.
- Missing values are rejected rather than automatically replaced.
- Values outside the binary range are rejected.
- The current validation is spreadsheet-based; no physical hardware testing or HDL simulation is claimed.

### 9. Conclusion

The digital controller logic was derived from the supplied practice data. A complete truth table and Boolean expression were prepared. Three validation cases were checked, including normal input, missing input and invalid input.

All three validation checks produced the expected results.

This project helped develop an understanding of digital logic specification, Boolean expressions, input validation and verification documentation.

### 10. Project Files

- Original practice data
- Data dictionary
- Validation template
- Truth table
- Validation results
- Validation screenshots
- Project README
