## EXPERIMENT NO. 1 –VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | Nikshitha M | **Reg. No.:** | 26009747 |
|---|---|---|---|
| **Date:** | 21.11.2026 | **Batch / Section:** | 26ODJ121 |# EXP-1

---

## AIM

a.   To verify Kirchhoff’s Voltage Law (KVL) for the given circuit. 

b.   To verify Kirchhoff’s Current Law (KCL) for the given circuits.

## APPARATUS REQUIRED:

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

<img width="1600" height="1165" alt="image" src="https://github.com/user-attachments/assets/9d9e1215-f95d-4047-9126-255c43371f16" />

**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1600" height="1101" alt="image" src="https://github.com/user-attachments/assets/4772ecf0-a937-4251-80a4-c83ab40cd4b9" />

**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1920" height="1011" alt="image" src="https://github.com/user-attachments/assets/2c43ac01-86e6-42ce-8df3-2cbbcc377c38" />

**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1548" height="825" alt="image" src="https://github.com/user-attachments/assets/15cb6f85-051a-4b9a-b860-497936219f76" />

**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | 100 |  16.68 V | 27.8 V | 55.6 V | 100.05 V|
| Practical | 100 | 16.7 V | 27.8 V | 55.6 V | 100.1 |

### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Total current It (A) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical |-1.48 A | 1.85 A |0.56 A | 52.63 V |
| Practical | 1.58 A | 1.05 A |0.53 A | 52.6 V|

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1600" height="965" alt="image" src="https://github.com/user-attachments/assets/5a0ae4ac-e7b4-4e06-b837-a9bd61bc3dd2" />
<img width="1600" height="711" alt="image" src="https://github.com/user-attachments/assets/3b9ae890-c97a-4309-976d-4ad73634360e" />

**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1600" height="1361" alt="image" src="https://github.com/user-attachments/assets/9fba5829-371c-4380-b4a5-96de54699bd3" />
<img width="1600" height="1275" alt="image" src="https://github.com/user-attachments/assets/45d00e1e-b39c-4bd6-8110-f65c3498546d" />

**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
