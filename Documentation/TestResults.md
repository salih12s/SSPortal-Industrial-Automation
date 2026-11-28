# Simulation validation notes

The following summarizes development-session observations and user-reported tests. It is not an independent formal FAT report. No final compile log, timestamped per-test records or physical commissioning results were supplied for this package.

| Scenario | Recorded evidence / status |
| --- | --- |
| Archive integrity | ZIP entries read successfully; CRC check passed. Archive metadata identifies V21. |
| Automatic production | Runtime screenshot shows production active, 64 total, 32 accepted, 32 rejected, step 20. |
| Production monitoring | Runtime screenshot shows 258 total, 129 accepted, 129 rejected, 50.0% acceptance, 5819 ms last cycle and 2887 ms current cycle. |
| Manual control | User reported successful press-and-hold operation and subsequent manual tests. No individual final-run evidence supplied. |
| Software interlocks | Implemented and tested during development as reported; no safety certification or physical validation. |
| Fault diagnostics and recovery | User reported successful jam / alarm screen test. Exact alarm-code mapping and final-run trace not independently verified. |
| Parameter adjustment | User reported successful operation after threshold test instructions. No individual product trace supplied. |
| Simulation reset recovery | Watch table screenshots showed ProductPosition 40 to 0, GoodExitSensor TRUE to FALSE and LineReady FALSE to TRUE after reset with permit disabled and then restored. |
| Final compile and test pass | User reported completion; final compile result and individual pass/fail records not supplied. Earlier HMI build had two warnings. |

## Repeatable acceptance checklist

- [ ] Restore archive in TIA Portal V21 and record PLC and HMI compile results.
- [ ] Confirm normal automatic start, stop and reset; check 5 kg acceptance and 6 kg rejection.
- [ ] Confirm manual motor and cylinder command / feedback behavior and software interlocks.
- [ ] Confirm counter consistency and counter reset with the line stopped.
- [ ] Inject a simulated product jam; verify the active fault code, description, step and stopped motion.
- [ ] Remove the jam, reset and verify restart with a new start command.
- [ ] Change maximum weight to 6.2 kg while stopped; verify new 6 kg products pass, then restore 5.2 kg.
- [ ] Verify simulation reset controls without modifying derived PLC status values.
- [ ] Test invalid parameters, HMI communication loss and unexpected mode changes; document limitations.

Physical machinery, safety-related functions and real network commissioning remain outside the validated scope.
