# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

## Student Details

| Particulars | Details |
|---|---|
| Student Name | Anish K |
| Register Number | 26019032 |
| Date | 27/11/26 |
| Batch / Section | 26ODJ088 |

## Aim

To study the operation of a Zener diode as a voltage regulator and determine its line regulation and load regulation.

## Apparatus Required

| S. No. | Apparatus | Specification / Quantity |
|---:|---|---|
| 1 | Zener diode | 1N4735A |
| 2 | Resistors | 1 kΩ and 10 kΩ |
| 3 | Regulated DC power supply | 0–30 V |
| 4 | Breadboard | 1 |
| 5 | Digital ammeter | 1 |
| 6 | Digital voltmeter | 1 |
| 7 | Decade resistance box | 1 |
| 8 | Connecting wires | As required |
| 9 | Proteus software | For simulation |

## Theory

A Zener diode is a specially designed semiconductor diode that is intended to operate in the reverse-breakdown region. When it is reverse biased and the reverse voltage reaches the Zener voltage, the diode conducts and maintains an almost constant voltage across it.

In a Zener voltage regulator, the Zener diode is connected in parallel with the load, while a series resistor is connected between the supply and the parallel combination. The series resistor limits the current and protects the diode. When the input voltage or load current changes within the operating range, the Zener current adjusts so that the load voltage remains approximately constant.

**Line regulation** describes the ability of the circuit to maintain a nearly constant output voltage when the input supply voltage changes while the load is kept constant.

**Load regulation** describes the ability of the circuit to maintain a nearly constant output voltage when the load changes while the input supply voltage is kept constant.

## Circuit Diagrams

### 1. Line Regulation Circuit

> **Insert the line regulation circuit diagram here.**

### 2. Load Regulation Circuit

> **Insert the load regulation circuit diagram here.**

## Procedure

### A. Line Regulation

1. Connect the circuit as shown in the line regulation circuit diagram.
2. Connect the Zener diode in reverse bias across the load, with the series resistor connected to the DC supply.
3. Keep the load resistance constant.
4. Switch on the DC supply and set the initial input voltage.
5. Measure and record the input voltage and output voltage.
6. Change the input voltage in suitable steps without exceeding the component ratings.
7. Record the corresponding output voltage for each input voltage.
8. Calculate the line regulation using the formula given below.

### B. Load Regulation

1. Connect the circuit as shown in the load regulation circuit diagram.
2. Keep the input supply voltage constant.
3. Set the load resistance to a suitable value and measure the output voltage.
4. Change the load resistance in suitable steps.
5. Record the output voltage for each load condition.
6. Note the no-load and full-load output voltages.
7. Calculate the load regulation using the formula given below.

## Observation and Tabulation

### A. Line Regulation

| S. No. | Input Voltage, Vin (V) | Output Voltage, Vo (V) | Remarks |
|---:|---:|---:|---|
| 1 |  |  |  |
| 2 |  |  |  |
| 3 |  |  |  |
| 4 |  |  |  |
| 5 |  |  |  |

### B. Load Regulation

| S. No. | Load Resistance (Ω) | Output Voltage, Vo (V) | Remarks |
|---:|---:|---:|---|
| 1 |  |  |  |
| 2 |  |  |  |
| 3 |  |  |  |
| 4 |  |  |  |
| 5 |  |  |  |

## Proteus Simulation

### 1. Line Regulation Simulation

> **Insert the Proteus circuit screenshot and output readings here.**

### 2. Load Regulation Simulation

> **Insert the Proteus circuit screenshot and output readings here.**

## Model Graphs

### 1. Line Regulation Graph

> **Draw or insert the line regulation graph here.**

### 2. Load Regulation Graph

> **Draw or insert the load regulation graph here.**

## Formulae

**1. Percentage line regulation**

\[
\%\text{ Line Regulation} = \frac{\Delta V_o}{\Delta V_{in}} \times 100
\]

where \(\Delta V_o\) is the change in output voltage and \(\Delta V_{in}\) is the change in input voltage.

**2. Percentage load regulation**

\[
\%\text{ Load Regulation} = \frac{V_{NL}-V_{FL}}{V_{FL}} \times 100
\]

where \(V_{NL}\) is the no-load output voltage and \(V_{FL}\) is the full-load output voltage.

**3. Series resistor**

\[
R_s = \frac{V_{in}-V_Z}{I_Z+I_L}
\]

where \(V_{in}\) is the input voltage, \(V_Z\) is the Zener voltage, \(I_Z\) is the Zener current and \(I_L\) is the load current.

## Precautions

1. Check the polarity of the Zener diode before making the connections.
2. Ensure that the Zener diode is connected in reverse bias for voltage regulation.
3. Use a suitable series resistor to limit the current.
4. Do not exceed the voltage and current ratings of the components.
5. Make or change circuit connections only when the power supply is switched off.
6. Check all connections before switching on the supply.

## Result

The operation of the Zener diode as a voltage regulator was studied. Line regulation and load regulation are to be calculated from the observed readings.

## Notes

> **Write additional notes here.**
