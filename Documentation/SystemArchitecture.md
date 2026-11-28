# System architecture

## Control blocks

| Block | Identifier | Responsibility |
| --- | --- | --- |
| Main | OB1 | Cyclic orchestration and block calls |
| FC_AnalogScaling | FC1 | Raw analog value to engineering units |
| FC_QualityCheck | FC2 | Weight range classification |
| FB_Motor | FB1 | Conveyor motor requests, feedback and timeout diagnostics |
| FB_Cylinder | FB2 | Pneumatic actuator request and position feedback |
| FB_Sequence | FB3 | Automatic production state machine |
| FB_PlantSim | FB4 | Simulated actuator and product movement / sensor feedback |
| FB_ProductionStats | FB5 | Counts, acceptance rate and cycle time |
| FB_ModeManager | FB6 | Mode selection, start permission, request arbitration and interlocks |

## Data blocks

| DB | Role |
| --- | --- |
| DB_IO (DB1) | Structured simulated inputs and outputs |
| DB_HMI (DB2) | Operator commands and displayed status |
| DB_Parameters (DB3) | Weight and timing parameters |
| DB_Motor_M1 (DB4) | Motor FB instance |
| FB_Cylinder_DB (DB5) | Additional cylinder instance; usage not independently confirmed |
| DB_Cylinder_C1 (DB6) | Cylinder FB instance |
| DB_Sequence (DB7) | Sequence FB instance |
| DB_Sim (DB8) | Simulation commands and state |
| DB_PlantSim (DB9) | Plant model FB instance |
| DB_ProductionStats (DB10) | Statistics FB instance |
| DB_ModeManager (DB11) | Mode manager FB instance |

## Control strategy

Automatic operation follows a state machine coordinating feeding, conveying, weighing and sorting. The mode manager arbitrates manual and automatic actuator requests. A start permission depends on operating conditions, actuator feedback and neutral manual commands; the sequence also checks its own readiness conditions, including a clear product path. The plant model reads commanded outputs and produces simulated sensor feedback.

Manual motion uses press-to-set and release-to-reset commands in the HMI. A communication interruption could prevent a release command from reaching the PLC; this is a known validation gap, not a safety-rated jog implementation.

## Parameters

Defaults shown in the DB_Parameters editor during development:

| Parameter | Type | Start value |
| --- | --- | --- |
| MotorStartTimeout | TIME | 3000 ms |
| MotorStopTimeout | TIME | 3000 ms |
| CylinderTimeout | TIME | 2000 ms |
| ConveyorTimeout | TIME | 10000 ms |
| WeightSettleTime | TIME | 1000 ms |
| WeightMinKg | REAL | 4.8 kg |
| WeightMaxKg | REAL | 5.2 kg |
| WeightFullScaleKg | REAL | 10.0 kg |

The HMI permits weight-limit editing and displays the remaining engineering parameters read-only. The warning to edit parameters only with production stopped is not itself a PLC-enforced write interlock.

## Simulation recovery

If a stopped simulated product remains at the exit sensor, the sequence can refuse a new start. The observed successful reset was: stop production, set `DB_Sim.PermitRequest` FALSE, set `DB_Sim.ResetPlant` TRUE, confirm `ProductPosition` = 0 and `GoodExitSensor` = FALSE, release ResetPlant, then restore PermitRequest. HMI controls were added for this workflow. These are simulation-only operations; no real-machine safety behavior is implied.

## Basis

Block names and identifiers are from the project tree screenshots; several names and the V21 product information were also confirmed in the uploaded archive. Functional descriptions are based on the development session and observed tests, not a full source-code audit.
