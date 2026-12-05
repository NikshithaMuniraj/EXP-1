## EXPERIMENT NO. 1 –VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | Nikshitha M | **Reg. No.:** | 26009747 |
|---|---|---|---|
| **Date:** | 21.11.2026 | **Batch / Section:** | 26ODJ121 |# EXP-1

--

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

<img width="1080" height="1270" alt="WhatsApp Image 2026-12-05 at 17 56 01" src="https://github.com/user-attachments/assets/e6f9c642-ac8d-4c68-b3c3-fbb45104598a" />



**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1030" height="1280" alt="WhatsApp Image 2026-12-05 at 17 56 33" src="https://github.com/user-attachments/assets/78bbe1fa-cd6f-4ef9-97aa-c060baf48e36" />



**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1671" height="883" alt="{0DE46079-17BC-4641-BAA3-D7753517E444}" src="https://github.com/user-attachments/assets/c40caa7a-0b7f-4eb8-b3f5-92c21b311d97" />

**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1263" height="675" alt="{30074ABC-36CF-4DCA-9922-E2028BFA01F4}" src="https://github.com/user-attachments/assets/8676e4f7-cae0-4381-b4db-7080960ba7b7" />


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

<img width="1280" height="720" alt="WhatsApp Image 2026-12-05 at 17 41 40" src="https://github.com/user-attachments/assets/530ce735-c224-42b9-91c6-b53e484fdc17" />
<img width="1280" height="720" alt="WhatsApp Image 2026-12-05 at 17 41 55" src="https://github.com/user-attachments/assets/43162423-7b43-4282-8728-e7c466d12ba5" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1280" height="1004" alt="WhatsApp Image 2026-12-05 at 17 42 22" src="https://github.com/user-attachments/assets/dbf4fa92-902d-4700-8bfa-ceae53a2eacb" />
<img width="1280" height="971" alt="WhatsApp Image 2026-12-05 at 17 42 41" src="https://github.com/user-attachments/assets/2fae8d01-c031-4765-b3f3-aba91306a0c6" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
