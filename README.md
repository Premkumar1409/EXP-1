## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** |Prem kumar  | **Reg. No.:** |26018961  |
|---|---|---|---|
| **Date:** | 10-12-2026| **Batch / Section:** |26ODJ153 |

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
<img width="768" height="944" alt="image" src="https://github.com/user-attachments/assets/4301014d-ffae-4f39-bc67-ebd213765c5e" />



**Figure 1:** KVL verification circuit

### B. KCL circuit diagram
<img width="768" height="905" alt="image" src="https://github.com/user-attachments/assets/c9533dff-5dfb-4c2c-be05-653a7bf32d29" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation
<img width="1307" height="746" alt="image" src="https://github.com/user-attachments/assets/4a1b6a4b-ad2c-4b8c-8b54-bf6c8a3b7e75" />



**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation
<img width="1497" height="901" alt="image" src="https://github.com/user-attachments/assets/00f13b36-e58f-4cd3-b3da-b4c31c13f88f" />



**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

<img width="1625" height="621" alt="image" src="https://github.com/user-attachments/assets/9b9e22a7-99ac-4e92-afab-b9c4a0fa2619" />


### B. KCL – Current measurements

<img width="1152" height="628" alt="image" src="https://github.com/user-attachments/assets/8169a9d0-f71c-41ce-8e67-07df94036299" />

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.
<img width="768" height="1024" alt="image" src="https://github.com/user-attachments/assets/439bc105-e5a2-4ba7-b5e8-e76d416a181d" />



**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.
<img width="576" height="1024" alt="image" src="https://github.com/user-attachments/assets/da158a45-7c29-4a7b-a6ab-4f96592ee6af" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
