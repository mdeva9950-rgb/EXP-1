## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** |Devandira prasad M  | **Reg. No.:** | 26017105 |
|---|---|---|---|
| **Date:** | 16/11/2026 | **Batch / Section:** | 26ODJ166 |
---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS




### A. KVL circuit diagram


<img width="1599" height="1500" alt="WhatsApp Image 2026-11-29 at 8 59 33 PM" src="https://github.com/user-attachments/assets/fa600c3e-7a35-429a-b78c-f92950581b3b" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1435" height="1600" alt="WhatsApp Image 2026-11-29 at 9 14 49 PM" src="https://github.com/user-attachments/assets/a06e18de-aad0-48f8-ba83-073dc1f0263e" />

**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1920" height="1080" alt="Screenshot 2026-10-05 103638" src="https://github.com/user-attachments/assets/428e8b5f-274a-4ea5-a7fd-488325cc3350" />

**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1920" height="1080" alt="Screenshot 2026-10-12 094439" src="https://github.com/user-attachments/assets/5ecf546a-436b-4fda-bc92-3dc926046469" />

**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | 100V | 16.63V | 27.8V | 55.6V | 100.05 |
| Practical | 100V | 16.7V | 27.8V | 55.6V | 100 |

### B. KCL – Current measurements

| S. No. | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | V(Total) |
|:---:|:---:|:---:|:---:|:---:|
| Theoritical | -1.58A | 1.05A | 0.53A | 52.63V |
| Practical | 1.58A | 1.05A | 0.53A | 52.6V |

## CALCULATIONS

### A. Verification of Kirchhoff's Voltage Law (KVL)

According to KVL, the algebraic sum of all voltage drops in a closed loop is equal to the supply voltage.

**Formula:**

Vs = VR1 + VR2 + VR3

**1. Theoretical Calculation:**

Given:

- Supply voltage, Vs = 100 V
- Voltage across R1 = 16.63 V
- Voltage across R2 = 27.8 V
- Voltage across R3 = 55.6 V

Substituting the values:

VR1 + VR2 + VR3

= 16.63 + 27.8 + 55.6

= **100.03 V**

Therefore,

Vs ≈ VR1 + VR2 + VR3

100 V ≈ 100.03 V

**2. Practical Calculation:**

Given:

- Supply voltage, Vs = 100 V
- Voltage across R1 = 16.7 V
- Voltage across R2 = 27.8 V
- Voltage across R3 = 55.6 V

Substituting the values:

VR1 + VR2 + VR3

= 16.7 + 27.8 + 55.6

= **100.1 V**

Therefore,

100 V ≈ 100.1 V

Hence, Kirchhoff's Voltage Law is verified.

**Figure 5:** KVL calculation

---

### B. Verification of Kirchhoff's Current Law (KCL)

According to KCL, the total current entering a node is equal to the total current leaving the node.

**Formula:**

I1 = I2 + I3

**1. Theoretical Calculation:**

Given:

- Total current, I1 = 1.58 A
- Branch current, I2 = 1.05 A
- Branch current, I3 = 0.53 A

Substituting the values:

I1 = I2 + I3

= 1.05 + 0.53

= **1.58 A**

Therefore,

1.58 A = 1.58 A

**2. Practical Calculation:**

Given:

- Total current, I1 = 1.58 A
- Branch current, I2 = 1.05 A
- Branch current, I3 = 0.53 A

Substituting the values:

I1 = I2 + I3

= 1.05 + 0.53

= **1.58 A**

Therefore,

1.58 A = 1.58 A

Hence, Kirchhoff's Current Law is verified.

**Figure 6:** KCL calculation

---

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were successfully verified theoretically, practically, and through Proteus simulation.
