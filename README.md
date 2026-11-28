# SSPortal | PLC-Based Automated Quality Inspection & Sorting

A Siemens S7-1200 industrial automation simulation for weight-based product inspection, sorting, operator control and production monitoring. Developed as a hands-on engineering portfolio project in TIA Portal V21, with an internally modelled conveyor, sensors and pneumatic reject actuator. The final HMI design displays SSPORTAL. The original TIA Portal backup retains its development name, SmartSort.

![Automatic production in Runtime (development capture)](Screenshots/01_Main_Runtime.png)

## Features

- Automatic product feeding, weighing, classification and sorting using a PLC state machine.
- Configurable weight acceptance thresholds and analog measurement scaling.
- Manual jog control of the conveyor and pneumatic cylinder, with software interlocks.
- Production counters, acceptance percentage and cycle-time monitoring.
- Active fault diagnostics, fault codes, sequence-step reporting and operator reset.
- Simulated plant reset and recovery controls, plus product-jam fault injection through a watch table.
- Five Turkish-language operator screens configured for a KTP700 Basic PN panel.

## Engineering stack

| Layer | Technology |
| --- | --- |
| PLC | SIMATIC S7-1200, CPU 1214C DC/DC/DC |
| Engineering | TIA Portal V21, STEP 7 Basic, WinCC Basic |
| Control logic | SCL (Structured Control Language), LAD (Ladder Diagram), FB / FC / DB / UDT |
| Operator interface | KTP700 Basic PN configuration, WinCC RT Simulator |
| Simulation | S7-PLCSIM V21, custom FB_PlantSim model |
| Network configuration | PN/IE, PLC 192.168.0.1, HMI 192.168.0.2 |

## System overview

```mermaid
flowchart TD
    HMI[WinCC HMI / RT Simulator] <-->|Commands and status| H[DB_HMI]
    H <--> M[FB_ModeManager]
    H <--> S[FB_Sequence]
    P[DB_Parameters] --> S
    P --> Q[FC_AnalogScaling / FC_QualityCheck]
    Q --> S
    S --> M
    M --> A[FB_Motor / FB_Cylinder]
    A --> O[DB_IO outputs]
    M --> O
    O --> V[FB_PlantSim]
    V --> I[DB_IO inputs]
    I --> A
    I --> S
    I --> M
    S --> T[FB_ProductionStats]
    T --> H
    HMI --> D[DB_Parameters / DB_Sim controls]
    D --> V
```

This diagram represents functional data flow, not the exact execution order or every PLC signal.

## Operator interface

| Screen | Function |
| --- | --- |
| Root screen | Live production visualization, start/stop/reset, mode selection and navigation |
| Manual_Control | Conveyor and cylinder jog control, feedback and interlock status |
| Static_Diagram | Production counts, acceptance percentage, cycle times and counter reset |
| Alarm_Diagnostics | Active fault status, numeric code, fault step and description |
| Parameter_Settings | Weight thresholds, read-only timing values and simulation recovery controls |

![Production statistics in Runtime](Screenshots/02_Statistics_Runtime.png)

Additional [screen images](Screenshots/) include editor views of the five-screen layout. The two Runtime images are from development before the HMI title was changed to SSPORTAL; they are not a recorded final-release acceptance run.

## Example operating scenario

With the default acceptance interval of 4.8–5.2 kg, a nominal 5 kg simulated product is accepted and a nominal 6 kg product is rejected. Raising the maximum to 6.2 kg while the line is stopped allows both simulated weights to pass. The alternating product generator intentionally produces a roughly 50% acceptance rate under the default limits; this is a test configuration, not a real manufacturing yield claim.

## Running the simulation

1. Install the compatible Siemens engineering and simulation software (TIA Portal V21, STEP 7 Basic, WinCC Basic, S7-PLCSIM V21).
2. Restore the original `.zap21` project archive using TIA Portal's project retrieval workflow. The archive is maintained separately; see [PLC notes](PLC/README.md).
3. Compile the PLC and HMI, start one PLCSIM instance, load the PLC program if necessary and confirm RUN mode.
4. Confirm simulation enable and permit settings in `DB_Sim`, then start HMI simulation.
5. Select automatic mode, verify the ready status and issue a start command. To recover a stopped simulation with a product still on the line, use the documented simulation-reset sequence.

See [architecture](Documentation/SystemArchitecture.md) and [validation notes](Documentation/TestResults.md) for more detail.

## Scope and limitations

This is an educational software simulation, not a commissioned physical machine or a safety-certified control system. No real PLC, motor, pneumatic actuator or physical PROFINET network was used to validate the release. Software interlocks are not a substitute for safety-rated control or electrical protection. HMI communication-loss handling, robust parameter validation and prevention of parameter edits during production are not fully verified. The full source was not independently audited, and the archive was checked for ZIP integrity rather than restored or recompiled outside TIA Portal. Alarm-code mappings should be verified against the actual SCL source before external use.
