# Design

## Context

See proposal.md for motivation and specs/senm3dx-sensor for the required behavior. The new block follows the library conventions: `Cmd`/`Cfg`/`Status` structures, `Status` extending `ST_StatusBase`, internal `E_` state enum with `{attribute 'to_string'}`, times converted to cycles, one folder per block. Existing POUs are not a model for the implementation (project rule); only these conventions carry over.

Facts about the device (controller repo `~/Documents/src/arduino/SENM3DX`, `docs/twincat-integration.md` and the `ethercat-interface` spec of change `senm3dx-controller-v1`; ESI `esi/SENM3DX.xml`):
- **Process data.** One RxPDO 0x1600 "Outputs" (6 × USINT) and one TxPDO 0x1A00 "Inputs" (4 × REAL, 5 × UINT, 7 × USINT, 33 bytes, packed, REALs at offsets 0-12). No CoE mailbox.
- **Entry names.** `GainX`, `GainY`, `GainZ` and `ChannelEnable` exist in both PDOs.
- **Values.** Field in mT, temperature in °C, NaN when not valid or the axis is off. DeviceFlags: bit0 DataValid, bit1 SensorOperational, bit2 CalValid, bit3 CalCorrupt, bit4 AsicEepromInvalid, bit5 Overrange, bit6 CmdError.
- **Handshake.** The device applies the fields selected by `CmdMask` once when `CmdCounter` differs from `CmdAck` while in OP, then sets `CmdAck := CmdCounter` with `CmdError` in the same image. On entering OP it sets `CmdAck := CmdCounter` without applying. Its internal busy timeout is 50 ms.
- **Free-running.** The device acquires at 1 kHz, not synchronised to the PLC. Consecutive reads at 1 ms differ by 0, 1 or 2. A firmware hang freezes the image with DataValid still set; the device resets itself within 1 s.
- **Gains at boot.** The controller adopts the sensor's power-up gains and never persists settings.

## Goals / Non-Goals

**Goals:**
- One instance and a set of links per controller; Tango reads field, temperature and status as plain attributes and changes gains with one command.
- No NaN ever reaches a floating-point comparison or arithmetic inside the block (see Risks).
- The handshake logic is fully testable without hardware.

**Non-Goals:**
- Distributed-clock synchronisation or oversampling: one sample per PLC cycle is enough for the 1 kHz device.
- Changes to `FB_CounterTimer` (NaN-aware window mean is a separate change).
- Any behavior change of the analog input blocks: their filter is only moved into `FB_MovingAverage` (Decision 5).
- Configuring the device over CoE (it has none) or checking its firmware version.

## Decisions

### 1. Files and state codes
New folder `Senm3dx/` with `FB_Senm3dx`, `ST_Senm3dxCmd`, `ST_Senm3dxCfg`, `ST_Senm3dxStatus` and `E_Senm3dxState`:

| Code | State | Meaning |
|---|---|---|
| 0 | `OFFLINE` | box not in OP, working counter error, or sample counter stagnant |
| 1 | `NO_SENSOR` | device online, SensorOperational = 0 |
| 2 | `READY` | operational, no command outstanding |
| 3 | `APPLYING` | Apply sent, acknowledge pending |

OFFLINE is 0, so an instance that has never been called or linked reads as offline, not as ready.

### 2. I/O variables, one per PDO entry
`VAR_INPUT ... AT %I*`: `FieldX`, `FieldY`, `FieldZ`, `Temperature` (REAL), `SampleCounter`, `RawX`, `RawY`, `RawZ`, `RawT` (UINT), `GainX`, `GainY`, `GainZ`, `ChannelEnable`, `ChipStatus`, `DeviceFlags`, `CmdAck` (USINT), and `EcState : UINT` (box InfoData `State`), `WcState : BOOL` (TRUE = error).

`VAR_OUTPUT ... AT %Q*`: `SetGainX`, `SetGainY`, `SetGainZ`, `SetChannelEnable`, `CmdMask`, `CmdCounter` (USINT).

Variable names equal the ESI entry names, so linking is a matter of matching names. Only the four output entries whose names also exist as inputs get the prefix `Set`; it says what they are: the values the PLC requests, as opposed to the inputs showing the values in effect. `CmdMask` and `CmdCounter` exist only as outputs and keep their names.

Alternatives considered:
- **Two packed structures** (`ST_Senm3dxIn` 33 B, `ST_Senm3dxOut` 6 B) linked as a whole. Fewer links, but `pack_mode 1` puts REALs at unaligned addresses when accessed in place, a known issue on ARMv7 (CE7), and whole-structure linking against single entries is fiddly in XAE 4024.
- **Linking only some entries.** Every entry is linked: raw counts, ChipStatus and SampleCounter are needed for diagnosis and offline detection.

`EcState` and `WcState` are required links. An unlinked `EcState` reads 0, which is not OP, so the block stays OFFLINE with `Offline: EtherCAT state 0` – a forgotten link is visible at once instead of silently disabling a check.

### 3. Online test, evaluated first in every call
Online = `(EcState AND 16#000F) = 8` (OP; upper bits are link and error flags, ignored) AND NOT `WcState` AND the counter is not stagnant.

Stagnation: the block counts consecutive calls in which `SampleCounter` equals the previous call's value. Limit = max(1, ⌈20 ms / task cycle time⌉) from `F_GetTaskCycleTime()`, computed in LREAL; ⌈ ⌉ because rounding down would make the check fire before 20 ms. In the first call after a PLC start the counter counts as changed.

Offline cause text, first match wins: `Offline: EtherCAT state <s>` (<s> the name of the low nibble's state, INIT, PREOP, BOOT or SAFEOP, else its number, e.g. 0 when unlinked), `Offline: working counter error`, `Offline: sample counter stagnant`.

### 4. NaN without floating-point operations
`Common/` gets two library functions working on the bit pattern via a `UNION` of REAL and DWORD:
- `F_RealNaN() : REAL` returns the quiet NaN 16#7FC00000.
- `F_IsNaN(Value : REAL) : BOOL` tests exponent all ones and mantissa non-zero.

The block passes device values through by plain assignment, writes `F_RealNaN()` while offline, and tests `F_IsNaN` before any value enters an average. No REAL comparison is ever made on device data. This avoids depending on whether the runtime traps invalid-operation FPU exceptions on comparisons with NaN (see Risks), and gives the later counter/timer change a ready helper.

Alternative considered: `Value <> Value`. Its result with NaN depends on the compiler and may be optimised away or trap.

### 5. Moving average extracted from the analog input into `FB_MovingAverage`
`FB_AnalogInputBase` already has a ring-buffer moving average, but it is part of the block's private members and `UpdateFilter`. It has:
- a buffer of `GVL_Param.AI_FILTER_MAX_LENGTH` REALs, an LREAL sum, count and index;
- size clamping with write-back to `Cfg.FilterSize`, and a restart on a size change;
- recomputation of the sum from the buffer when the index wraps, which limits drift at amortised O(1) cost;
- `RestartFilter()`.

That code moves unchanged in behavior into a new public block `Common/FB_MovingAverage`:

| Member | Meaning |
|---|---|
| `SetSize(Size : DINT) : DINT` | clamps to 1..`AI_FILTER_MAX_LENGTH`, restarts if the effective size changed, returns the effective size for the caller to write back |
| `AddValue(Value : REAL)` | adds a value, dropping the oldest once full |
| `Restart()` | empties the average; size unchanged |
| `Mean : REAL` (property) | mean of the stored values; NaN when empty |
| `Count : UDINT` (property) | number of stored values |

`FB_AnalogInputBase` keeps one instance. `UpdateFilter` becomes `SetSize` + `AddValue`, and `RestartFilter()` calls `Restart()`. Its public interface and behavior stay the same, and the existing analog input and Femto tests must pass unchanged. "NaN when empty" does not reach the analog input, because it always adds before it reads the mean.

`FB_Senm3dx` has four instances, one per value. It calls `SetSize(Cfg.FilterSize)` once per call for all four. All four share `AI_FILTER_MAX_LENGTH`, so one parameter sizes every moving average of the library: 4 × 4 KiB per SENM3Dx instance with the default 1000.

`FB_MovingAverage` is public, not hidden. The test project needs to reach it, and experiment programs may use it too. Its header documents it like any library block, without the `Cmd`/`Cfg`/`Status` interface, since it isn't controlled over ADS.
- **What enters an average.** A sample is added when the device is online, DataValid is set and the value is not NaN.
- **Restarts.** An axis average restarts when that axis's `GainX/Y/Z` or `ChannelEnable` bit differs from the previous call. All four restart on a `FilterSize` change and on every transition to OFFLINE or NO_SENSOR.

Alternatives considered:
- **Using `FB_AnalogInputBase` as the averager.** It brings scaling, terminal status and its own `Status`, none of which apply.
- **A second ring buffer and a separate `SENM3DX_FILTER_MAX_LENGTH`.** It would duplicate tested code, and separate sizing isn't needed.

### 6. Command handshake owned by the block
The block is the only writer of its output variables.

- **Idle.** `CmdMask = 0` whenever no command is outstanding. Any counter change the device sees outside an Apply then applies nothing. Example: after a PLC reset with EtherCAT staying in OP, `CmdCounter` drops to 0, the device acknowledges 0 and applies nothing. This is how "no unrequested commands" holds even across PLC restarts.
- **Accepted Apply.** Validation order:
  1. state READY;
  2. every range in {20, 40, 400, 4000};
  3. mapped to codes 0-3.

  The block then computes the mask: bit0-2 where the requested code differs from `GainX/Y/Z`, bit3-5 where the requested enable differs from the `ChannelEnable` bit. With mask 0 the command completes at once (spec "Nothing to apply"). Otherwise it:
  1. writes all requested values to `SetGainX/Y/Z` and `SetChannelEnable`, and the mask to `CmdMask`;
  2. sets `CmdCounter := CmdCounter + 1`, adding 1 more if the result equals `CmdAck`, so the device always sees a change;
  3. enters APPLYING and starts the timeout counter (500 ms in cycles via `F_MsToCycles`, at least 1).
- **APPLYING.**
  - `CmdAck = CmdCounter`: read `DeviceFlags` bit6 from the same image. If set: command error `Apply failed: device rejected the command`. Then set `CmdMask := 0` and go to READY.
  - Timeout: command error `Apply failed: no acknowledge within 500 ms`, mask 0.
  - Offline or sensor not operational: command error `Apply failed: device offline` or `Apply failed: sensor not operational`, mask 0. The state follows the condition.
- **Cmd flag.** `Cmd.Apply` is processed and cleared in the next call (ads-interface). Its result is visible as APPLYING or READY at that moment. `Apply()` is the ST method with the same body.

Alternative considered: sending all six fields on every Apply (mask 16#3F). Simpler, but rewriting an unchanged gain makes that axis invalid for a few ms for no reason.

### 7. Status members and error precedence
`ST_Senm3dxStatus` extends `ST_StatusBase`:

| Members | Type | Content |
|---|---|---|
| `FieldXMt`, `FieldYMt`, `FieldZMt`, `TemperatureC` | REAL | device values, NaN pass-through, NaN while offline |
| `FieldXFilteredMt` … `TemperatureFilteredC` | REAL | averages (Decision 5) |
| `DataValid` | BOOL | online AND device DataValid |
| `GainCodeX/Y/Z` | USINT | gain code in effect |
| `RangeXMt/YMt/ZMt` | INT | range in effect, 20/40/400/4000 |
| `EnableX/Y/Z` | BOOL | channel in effect |
| `SensorOperational`, `CalValid`, `CalCorrupt`, `AsicEepromInvalid`, `Overrange` | BOOL | device flags |
| `RawX`, `RawY`, `RawZ`, `RawT` | UINT | ADC counts |
| `SampleCounter` | UINT | device sample counter |
| `ChipStatus` | USINT | sensor STATUS register |
| `EcState` | UINT | box EtherCAT state |
| `FilterSize` | DINT | effective filter size |

`Cfg`: `RangeXMt`, `RangeYMt`, `RangeZMt` (INT, default 4000), `EnableX/Y/Z` (BOOL, default TRUE), `FilterSize` (DINT, default 50, live, clamped and written back as in the analog input). `Cmd`: `Apply`.

While offline, the settings-in-effect members keep their last online value. Only the measured values become NaN.

`Error` = any condition error OR a pending command error. `ErrorText` shows the first of:
1. offline cause;
2. sensor not operational;
3. pending command error.

The command error is stored separately and cleared by the next accepted Apply (ads-interface), so it reappears when a condition clears before then.

### 8. Test double in the test project
`MBIDivB_Tests` gets `FB_Senm3dxSimulator`. It reads the block's output variables and writes its input variables, emulating the device:
- counter advance per cycle;
- handshake with configurable acknowledge delay;
- ack with CmdError, or no ack;
- panel changes;
- DataValid gaps, NaN on disabled axes;
- OP/SAFEOP and WcState;
- a frozen image.

Tests assign the block's `AT %I*` variables directly (unlinked in the test project), as the Femto tests do with `Overload`. `PRG_EXAMPLE` uses the same simulator so `tools/ads_example.py` can exercise Apply over ADS.

### 9. Documentation
- **Declaration header:** purpose, link table (entry → variable, `State`/`WcState`), ST usage, every Cmd/Cfg/Status member with unit, state codes, and the note that panel changes win until the next Apply.
- **README:**
  - section "SENM3DX setup for FB_Senm3dx": ESI installation with a pointer to the controller repo, linking including InfoData `State`, required task cycle (≤ 20 ms useful, 1 ms recommended);
  - a NaN note pointing at the counter/timer limitation;
  - the `FilterSize` row in the live-parameter table.

## Risks / Trade-offs

- **[FPU exceptions on NaN]** If the runtime traps invalid operations, an ordered comparison with NaN could stop the PLC. → The block never compares device REALs (Decision 4). A TcUnit test feeds NaN through every path on the x64 test runtime. The CE7 build is checked on the lab controller before first use there. Downstream code (Tango, counter/timer) receives NaN by user decision; this is documented.
- **[InfoData `State` not offered for the EasyCAT box]** → Verify in XAE when linking the first time. If the box lacks InfoData, enable it in the master's advanced settings ("Include State" / box InfoData). Record the exact steps in the README. If impossible, open a follow-up; there is no silent fallback.
- **[Panel change during APPLYING]** The command reports success although the panel changed the value right after (last writer wins). → `Status` always shows what is in effect; documented.
- **[Apply timeout with late acknowledge]** After a timeout the mask is zeroed. A device still processing may then read mask 0 and apply nothing, or may have applied already. → Either way `Status` shows the truth; the error text tells the client to check.
- **[Counter/timer NaN points]** A gain change during an acquisition makes the affected points NaN. → Documented; NaN-aware window mean is a follow-up change.
- **[Stagnation on slow tasks]** On a task slower than 20 ms a single unchanged read already means offline. That is correct for a 1 kHz device but leaves no margin for a missed EtherCAT frame. → README recommends a 1 ms task.

## Migration Plan

1. Implement, test and release 1.2.0 following the code-style release process.
2. Experiments adopt 1.2.0 when they install a SENM3DX; 1.1.0 users are unaffected, since no existing behavior changes.
3. Rollback: switch the reference back to 1.1.0.

## Open Questions

- The exact XAE path for linking the box's InfoData `State` on the EasyCAT box. It is found during the first link and written into the README; it doesn't change the block.
