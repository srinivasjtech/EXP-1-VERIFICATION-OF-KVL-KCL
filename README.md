## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | SRINIVAS J | **Reg. No.:** | 212225230276  |
|---|---|---|---|
| **Date:** | 4/12/26 | **Batch / Section:** | 26OD2248 |

---

# AIM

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


<img width="1576" height="866" alt="Screenshot 2026-10-10 102956" src="https://github.com/user-attachments/assets/f91134a9-f9a6-4dd5-b756-4676eeba5258" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1577" height="827" alt="Screenshot 2026-10-10 104046" src="https://github.com/user-attachments/assets/c96376ff-5ccf-482f-af1f-d3c6dff40909" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | 100 | 1668 | 27.8 | 55.6| 100.05|
| Practical | 100 | 16.7 | 27.8 | 55.6 | 100.1 |

### B. KCL – Current measurements

| S. No. | I30(A) | I50 (A) | I100 (A) | VA (A) | 
|:---:|:---:|:---:|:---:|:---:|
| Theoritical | -1.48 | 1.85 | 0.56 | 52.63 | 
| Practical | 1.58 | 1.05 | 0.53 | 52.6 | 

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1200" height="1600" alt="exp 1 img 1" src="https://github.com/user-attachments/assets/6bacb190-ced1-4c3f-8ece-09c589e51072" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1200" height="1600" alt="exp1 img 1" src="https://github.com/user-attachments/assets/ddb7e3bf-5b0f-4b84-91eb-37dc21bde8bc" />

**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
