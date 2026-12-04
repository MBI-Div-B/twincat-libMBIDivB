# Tasks

Notes for implementation:
- Write everything from specs/ and design.md. Existing POUs show conventions only (`Cmd`/`Cfg`/`Status`, `ST_StatusBase`, `to_string` enums, headers), not how to implement. Where something is unsettled, ask instead of copying.
- Device facts come from the controller repo `~/Documents/src/arduino/SENM3DX` (`docs/twincat-integration.md`, `esi/SENM3DX.xml`). Don't re-derive them from memory.
- Sources are written on Linux. "Builds" means the library and `MBIDivB_Tests` compile without errors or warnings in TwinCAT XAE 3.1.4024. "Tests pass" means the TcUnit run of `MBIDivB_Tests` on the local runtime reports no failures. Both need the Windows engineering PC: tick those tasks only after the user reports the result.

## 1. Foundations

- [x] 1.1 Bump the library project version to `1.2.0.0` with `Released` false; verify the library builds and the Library Manager of `MBIDivB_Tests` shows 1.2.0 after installing locally
- [x] 1.2 Add `F_RealNaN` and `F_IsNaN` to `Common/` using a REAL/DWORD `UNION`, no floating-point operations (Decision 4), with header comments; add tests: `F_IsNaN(F_RealNaN())` TRUE; FALSE for 0.0, -1.5, +/-max REAL; TRUE for the device's NaN pattern and a negative NaN. Verify the library builds and tests pass

## 2. Data types and averaging

- [x] 2.1 Create folder `Senm3dx/` with `E_Senm3dxState` (OFFLINE 0, NO_SENSOR 1, READY 2, APPLYING 3, `to_string`), `ST_Senm3dxCmd` (`Apply`), `ST_Senm3dxCfg` (ranges 4000, enables TRUE, `FilterSize` 50) and `ST_Senm3dxStatus` extending `ST_StatusBase` with the members of Decision 7; verify the library builds and every outward member type is BOOL, integer, REAL or STRING
- [x] 2.2 Create `Common/FB_MovingAverage` (design.md Decision 5: `SetSize`, `AddValue`, `Restart`, `Mean` NaN when empty, `Count`; buffer of `AI_FILTER_MAX_LENGTH`, sum recomputed on wrap) with a header comment. Add tests: constant input; fewer values than size; size change restarts; size 0 and above the maximum clamped and returned; `Mean` NaN after restart; sum after 10 wraps equal to a fresh sum within 1e-6 relative. Verify tests pass
- [x] 2.3 Refactor `FB_AnalogInputBase` onto one `FB_MovingAverage` instance (`UpdateFilter` → `SetSize` + `AddValue`, `RestartFilter()` → `Restart()`, remove the old buffer members), and add `FB_Senm3dx` to the memory table in the `GVL_Param` header (4 × `AI_FILTER_MAX_LENGTH` × 4 B). Verify the existing analog input and Femto tests pass unchanged

## 3. Test double

- [x] 3.1 Create `FB_Senm3dxSimulator` in `MBIDivB_Tests/POUs` (Decision 8): advances `SampleCounter` per call; implements the handshake from the controller's `ethercat-interface` spec (apply on counter change in OP, ack with `CmdError`, baseline on entering OP); configurable ack delay, ack with error, no ack; panel change, DataValid gap, NaN on disabled axes, OP/SAFEOP, `WcState`, frozen image. Verify the test project builds and a smoke test with a 3-cycle ack delay shows the ack after 3 calls

## 4. FB_Senm3dx: values and online state

- [x] 4.1 Implement `FB_Senm3dx` I/O variables per Decision 2 (inputs named like ESI entries, outputs `SetGainX/Y/Z`, `SetChannelEnable`, `CmdMask`, `CmdCounter`, inputs `EcState`, `WcState`), the online test and stagnation limit (Decision 3), the states OFFLINE/NO_SENSOR/READY with condition errors and cause texts, pass-through of values and flags, NaN while offline, and the settings in effect (code, range, enable); verify the library builds
- [x] 4.2 Add tests for the scenarios of requirements "Field and temperature values", "Data validity", "Values while offline", "Settings in effect visible", "Device status flags", "Offline detection" (20 cycles on 1 ms, SAFEOP, `WcState`, recovery, unlinked `EcState` → `EtherCAT state 0`) and "Sensor not operational", including NaN on every value path without a runtime exception; verify tests pass
- [x] 4.3 Wire the four averages into the block (only online, valid, non-NaN samples; restart per axis on gain/enable change in effect, all on `FilterSize` change and on entering OFFLINE/NO_SENSOR; `FilterSize` clamped and written back); add tests for "Moving average", "Filter size" and "Average restart on setting change" (Y gain change leaves X, Z, T averages untouched); verify tests pass

## 5. FB_Senm3dx: Apply command

- [x] 5.1 Implement `Cmd.Apply` and `Apply()` per Decision 6: validation order, range-to-code mapping, change mask, nothing-to-apply completion, counter increment skipping `CmdAck`, `CmdMask` 0 when idle, APPLYING with 500 ms timeout, outcomes, command error kept until the next accepted Apply, error precedence of Decision 7; verify the library builds
- [x] 5.2 Add tests against the simulator for "Apply command" (only Y selected, flag cleared → APPLYING or READY), "Nothing to apply", "Apply rejected" (range 100, OFFLINE, APPLYING), "Apply failure" (ack with error, no ack within 500 cycles, offline during APPLYING) and "No unrequested commands" (PLC start with differing `Cfg`, device re-entering OP, counter reset to 0 with mask 0 applies nothing); verify tests pass

## 6. Documentation

- [x] 6.1 Write the `FB_Senm3dx` declaration header (purpose, link table, ST usage, every Cmd/Cfg/Status member with unit, state codes, panel-wins note, NaN note); verify it lists every member of the three structures and every state of `E_Senm3dxState`
- [x] 6.2 Add the README section "SENM3DX setup for FB_Senm3dx" (ESI install with pointer to the controller repo, link table incl. InfoData `State` and `WcState`, 1 ms task recommendation, NaN and counter/timer note) and the `FilterSize` row of the live-parameter table; verify the link table matches the I/O variables of 4.1

## 7. Integration and release 1.2.0

- [x] 7.1 Add `Hall1 : FB_Senm3dx` driven by `FB_Senm3dxSimulator` to `PRG_EXAMPLE`, and extend `tools/ads_example.py` with the type check of all new members and an Apply of `RangeYMt := 400` that waits for READY and checks `Status.RangeYMt`; verify the script passes against the local runtime
- [x] 7.2 Link an instance to a real SENM3DX box in the test environment (user adds the box from the ESI), record the exact InfoData `State` link path in the README, and check field values, an Apply from ADS, a panel gain change, and OFFLINE when the controller is unplugged; verify by the user's report
- [x] 7.3 Check naming and documentation conventions in the new sources (prefixes, PascalCase without data type prefixes, `Ms`/`Mt`/`C` unit suffixes, headers present); verify the grep used for the 1.1.0 release check returns nothing for the new folder
- [x] 7.4 Generate `GVL_LibInfo` for 1.2.0, set `Released`, save `MBIDivB.library`, tag `v1.2.0` and publish a GitHub release with the library as asset; verify `pre-commit run --all-files` and the full test suite pass on the tagged commit, and `GVL_LibInfo.Version` reads `1.2.0`

## Workflow follow-up

- Separate change: NaN-aware window mean in `FB_CounterTimer` (skip NaN samples, point NaN only if all were NaN).
- Update the SENM3DX wiki page with the library block once released.
- Archive this change after release 1.2.0 is published and reviewed.
