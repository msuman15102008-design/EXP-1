## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:Suman M** |  | **Reg. No.:26018167** |  |
|---|---|---|---|
| **Date:04-12-2026** | | **Batch / Section:26ODJ153** | |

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

<img width="1600" height="1472" alt="WhatsApp Image 2026-12-04 at 6 43 17 PM" src="https://github.com/user-attachments/assets/7f654283-84f7-47fd-8906-5a91f2f19e4f" />

**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1600" height="1564" alt="WhatsApp Image 2026-12-04 at 6 43 18 PM" src="https://github.com/user-attachments/assets/c8f9ff4c-1609-4fa9-9e6c-e2af538f2456" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1425" height="746" alt="WhatsApp Image 2026-12-04 at 6 18 06 PM" src="https://github.com/user-attachments/assets/22d2d09f-2df1-4e6d-b087-9fec0ac1b608" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1425" height="746" alt="WhatsApp Image 2026-12-04 at 6 18 06 PM" src="https://github.com/user-attachments/assets/0e8dd3e1-d3ac-4465-9c33-a8a308cfddc2" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

<img width="1297" height="769" alt="WhatsApp Image 2026-12-04 at 6 43 18 PM (1)" src="https://github.com/user-attachments/assets/6e3a7345-117f-42c2-a611-d859131e6973" />


### B. KCL – Current measurements

<img width="1600" height="999" alt="WhatsApp Image 2026-12-04 at 6 43 18 PM (2)" src="https://github.com/user-attachments/assets/6bc2c733-5ac6-4575-a52f-f1386c085556" />


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1600" height="1334" alt="WhatsApp Image 2026-12-04 at 6 43 19 PM" src="https://github.com/user-attachments/assets/5a7a3f87-1a6b-44b1-9142-e4530e8501f7" />
<img width="1600" height="648" alt="WhatsApp Image 2026-12-04 at 6 43 19 PM (1)" src="https://github.com/user-attachments/assets/e20cb1f2-493c-401a-bd6b-23f4d49f4971" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1050" height="1464" alt="WhatsApp Image 2026-12-04 at 6 43 19 PM (2)" src="https://github.com/user-attachments/assets/deb7a69a-033e-426c-9328-9295a0c04248" />

<img width="1600" height="1194" alt="WhatsApp Image 2026-12-04 at 6 43 20 PM" src="https://github.com/user-attachments/assets/d9368c1d-a1aa-4bb3-beef-abaf76b82f9c" />



**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
