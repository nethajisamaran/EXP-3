## EXPERIMENT NO. 3 – STAIRCASE WIRING

| nethaji samaran j | | 26015547 | |
|---|---|---|---|
| 4-12-26 | | 26ODJ121 | |

---

## AIM

To control the status of the given lamp by using two-way switches.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range / Type | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Incandescent lamp | 60 W | 1 No. |
| 2 | Lamp holder | Pendant type | 1 No. |
| 3 | SPDT switch | 230 V, 5 A | 2 Nos. |
| 4 | Wires | 1/18" | As required |
| 5 | PVC pipe | 1/4" | As required |
| 6 | Wooden board | — | 1 No. |
| 7 | Round block | — | 1 No. |
| 8 | Simulation software | Proteus Design Suite | 1 |

## THEORY

- A two-way switch is installed near the first step of the stairs. The other two-way switch is installed at the upper part where the stairs end.
- The light point is provided between the first and last stair at an adequate location and height. If the light is switched on by the lower switch, it can be switched off by the switch at the top, or vice versa.
- The circuit can also be used in places like a bedroom, where the person need not walk back to the place from where the light was switched on in order to switch it off.
- Two numbers of two-way switches are used for this purpose. The supply is given to the switch at the short-circuited (common) terminal.
- The connection to the light point is taken from the similar short-circuited (common) terminal of the second switch. The other two independent terminals of each switch are connected through cables.

## PROCEDURE

1. Place the accessories on the wiring board as per the circuit diagram.
2. Place the PVC pipe and insert two wires into the PVC pipe.
3. Take one wire; connect one end to the phase side and the other end to the middle (common) point of SPDT switch 1.
4. The upper point of SPDT switch 1 is connected to the lower point of SPDT switch 2.
5. The lower point of SPDT switch 1 is connected to the upper point of SPDT switch 2.
6. Another wire is taken through the PVC pipe, and the middle (common) point of SPDT switch 2 is connected to one end of the lamp holder.
7. The other end of the lamp holder is connected to the neutral line.
8. Screw the accessories on the board and switch on the supply.
9. Test the circuit for all possible combinations of switch positions.

## A. DIRECT CONNECTION

### Circuit diagram
<img width="1482" height="996" alt="image" src="https://github.com/user-attachments/assets/d5aa05c5-c0ec-44ef-8862-23c1d9f2ada6" />



**Figure 1:** Staircase wiring – direct connection

### Tabulation 1: Truth table – direct connection
<img width="1530" height="1536" alt="image" src="https://github.com/user-attachments/assets/a85b7f6f-d6e4-4e35-9821-2eb61bb805f1" />


*Enter the switch position as UP / DOWN (or 1 / 0) and the lamp status as ON / OFF for each combination.*


## B. CROSS CONNECTION

### Circuit diagram

<img width="1182" height="1354" alt="image" src="https://github.com/user-attachments/assets/2c2b18a0-5075-4602-8d16-e68248d00639" />

**Figure 2:** Staircase wiring – cross connection

### Tabulation 2: Truth table – cross connection

*Enter the switch position as UP / DOWN (or 1 / 0) and the lamp status as ON / OFF for each combination.*
<img width="1296" height="1421" alt="image" src="https://github.com/user-attachments/assets/4850a628-f08a-45b7-813b-a2f3e2aee9b2" />


## SIMULATION USING PROTEUS

Build both the direct and cross connection circuits in Proteus using an AC source, two SPDT switches and a lamp. Run the simulation for each switch combination and paste screenshots showing the lamp ON and OFF states.

### A. Direct connection – simulation
<img width="1253" height="739" alt="image" src="https://github.com/user-attachments/assets/12de86f2-7ea3-428b-9e41-03156aec3cce" />



**Figure 3:** Proteus simulation – direct connection

### B. Cross connection – simulation
<img width="1067" height="441" alt="Screenshot 2026-11-18 152101" src="https://github.com/user-attachments/assets/3faa0bcd-4838-4551-94a3-283cd1bec702" />

**Figure 4:** Proteus simulation – cross connection

## RESULT

Thus, the staircase wiring was connected and tested for both direct and cross connections, and the lamp was controlled from two different places using two-way switches.
