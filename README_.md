# Modul 3.2 ABB - TwinSAFE homework

Safety program for the Mehnert training cell "Modul 3.2 ABB", made in TwinCAT 3 for the safety programming course.

The program is based on the electrical drawings (project P20302, Rev 1.0, EPLAN). It was only built and checked in the software. 

Name: Benadda Ahmed Zakaria 
Date: 26/11/2026

---

## What is in the project

| Part | Name in the solution | What it is |
|---|---|---|
| Solution | `Safety_PLC_Project` | the whole TwinCAT solution |
| Standard PLC project | [PLC project name, mine shows as `SAFETY`] | normal PLC code, only talks to the safety side |
| Safety project | `Safety_Module32` | the TwinSAFE group with the logic |
| I/O tree | Device 1 (EtherCAT) | the devices from the drawings |

TwinCAT version used: XAE build 4026.25 (the Safety editor has to be installed).

---

## How it works in short

There are two programs. The standard PLC does the normal things (reads the reset button, sends restart). The safety project does everything safety related (E-stops, light curtain, door, drawers, switching off the outputs). They only share a few simple signals through the global variable list `GVL_Safety`.



---

## I/O device tree

Taken from sheet UV/100, UV/107 (CU1128) and TABLE/20 of the drawings.

```
Device 1 (EtherCAT)            <- the PC (C6017), master
  107KF1  CU1128               <- star distributor
    120KF1  EP2008-0001
    125KF1  EP2028-0001
    170KF1  EP1957-0022        <- safety box 1
    171KF1  EP1957-0022        <- safety box 2
    172KF1  EP1957-0022        <- safety box 3 (marked "optional" in the drawing)
    Box 2 (CU1128-B)
      140KF1  EP7211-0034      <- servo box, conveyor 1
      141KF1  EP7211-0034      <- servo box, conveyor 2
    Box 3 (CU1128-C)
      102KF1  EK1100
        110KF1  EL1008
        111KF1  EL1008
        130KF1  EL2535-0002
        130KF2  EL2535-0002
        130KF3  EL2535-0002
        103KF1  EL9930
        103KF2  EL6910         <- robot safety logic, not programmed
        103KF3  EL6631
```


---

## Safe inputs and outputs

All three boxes are EP1957-0022 (8 safe inputs, 4 safe outputs). Each input pair is one two-channel device.

### Box_170KF1 (sheet 170)

| Connector | Device | Variables |
|---|---|---|
| X01, Module 1 | E-stop PITgatebox | `EStop_Box_1`, `EStop_Box_2` |
| X02, Module 2 | E-stop control panel | `EStop_Panel_1`, `EStop_Panel_2` |
| X03, Module 3 | MSV6 pressure switch | not used in the logic |
| X04, Module 4 | Light curtain | `LightCurtain_1`, `LightCurtain_2` |
| X05, Out 1 | STO conveyor 1 | `STO_Conveyor1` |
| X06, Out 2 | STO conveyor 2 | `STO_Conveyor2` |

### Box_171KF1 (sheet 171)

| Connector | Device | Variables |
|---|---|---|
| X01, Module 1 | Magnetic door | `Door_1`, `Door_2` |
| X02, Module 2 | Drawer 1 | `Drawer1_1`, `Drawer1_2` |
| X03, Module 3 | not used (moved to the PLC card in the drawing) | - |
| X04, Module 4 | Drawer 2 | `Drawer2_1`, `Drawer2_2` |
| X05, Out 1 | Pilot auxiliary air valve | `Valve_PilotAir` |
| X06, Out 2 | Pressure build-up / exhaust valve (MSV6) | `Valve_MSV6` |

### Box_172KF1 (sheet 172)

| Connector | Device | Variables |
|---|---|---|
| X05, Out 1 | Door guard locking, control 1 (S31) | `DoorLock_1` |
| X06, Out 2 | Door guard locking, control 2 (S41) | `DoorLock_2` |

The other channels are marked "entfällt" or moved in the drawings, so they are not linked.

---

## Standard (PLC) signals

Defined in `GVL_Safety`. Outputs are written by the PLC, inputs are read by the PLC.

| Variable | Direction | Use |
|---|---|---|
| `bRestart` (and extra copies) | PLC to safety | restart for the safety blocks, copy of the reset button |
| `bErrAck` | PLC to safety | error acknowledge |
| `bRunSafety` | PLC to safety | run signal for the safety group |
| `bButtonModuleOn` | PLC input | PITgatebox "Modul Ein" button, EL1008 111KF1 channel 1 |
| `bButtonReset` | PLC input | PITgatebox "Quittieren" button, EL1008 111KF1 channel 5 |

---

## Logic

Everything is in `TwinSafeGroup1`.

1. **Block_EStop** (safeEstop): the four E-stop channels and restart. Output `EStop_OK`.
2. **Block_Guards1** (safeMon): light curtain and door. Output `LightCurtain_OK`.
3. **Block_Drawers** (safeMon): drawer 1 and drawer 2. Output `Drawer1_OK`.
4. **Main AND block**: `EStop_OK`, `LightCurtain_OK` and `Drawer1_OK`. Output `All_OK`.
5. **Output blocks** (one AND block each, because one output variable can only be written once):
   - `Block_STO1` -> `STO_Conveyor1`
   - `Block_STO2` -> `STO_Conveyor2`
   - `Block_PilotAir` -> `Valve_PilotAir`
   - `Block_MSV6` -> `Valve_MSV6`
   - `Block_Lock1` -> `DoorLock_1`
   - `Block_Lock2` -> `DoorLock_2`

All outputs of 1 to 4 follow `All_OK`, except the door lock outputs, which follow `LightCurtain_OK`.

Each safeMon / safeEstop block got its own restart variable, because one variable could not be placed on several blocks.

---

## How to open it

1. Open `Safety_PLC_Project.sln` in TwinCAT XAE.
2. Build the solution (Build > Build Solution).
3. Check the Error List, it should be empty [or write down what is left].

