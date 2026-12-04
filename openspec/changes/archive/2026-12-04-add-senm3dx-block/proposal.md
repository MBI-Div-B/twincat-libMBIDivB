# Proposal

## Why

The new Senis SENM3Dx controller (ESP32 + EasyCAT) delivers calibrated 3-axis magnetic field and sensor temperature at 1 kHz over EtherCAT, and accepts gain and channel commands through a counter/acknowledge handshake. Without a library block, every experiment would have to re-implement that handshake, the validity rules and the fault detection (a frozen input image still reads "valid") in its own `MAIN`, and expose them to Tango in its own way.

## What Changes

- New `FB_Senm3dx` for one SENM3Dx controller, linked to its EtherCAT process data and its box state:
  - field X/Y/Z in mT and temperature in °C, passed through as the device sends them (NaN when a sample is not valid or the axis is off), plus a validity flag;
  - moving-average filtered field and temperature with a live filter size, built from valid samples only and restarted when an axis's gain or channel changes;
  - gain (measurement range ±20/40/400/4000 mT) and channel enable for X/Y/Z, sent by an explicit `Cmd.Apply` / `Apply()` that runs the device's command handshake and reports the outcome;
  - the gains, ranges and channels actually in effect, which may also be changed from the controller's front panel;
  - device and sensor status (calibration valid/corrupt, ASIC EEPROM, overrange, raw counts);
  - condition errors when the device is offline (not in OP, working-counter error, sample counter stagnant) or the sensor is not operational.
- The block never sends gain or channel settings on its own, neither at PLC start nor after a reconnect.
- The moving average of the analog input blocks moves into a new block `FB_MovingAverage`, which the SENM3Dx block uses too. The analog input behavior does not change; the SENM3Dx averages share the analog inputs' maximum filter length parameter.
- Release 1.2.0. All 1.1.0 symbol paths and behavior stay unchanged.

Out of scope:
- `FB_CounterTimer` treats NaN like any other sample, so a point whose window contains an invalid SENM3Dx sample is NaN. Skipping NaN in the window mean is left to a separate change.
- Hardening of the controller's SPI frame checks, front-panel behavior and calibration writing (controller repository).

## Capabilities

### New Capabilities

- `senm3dx-sensor`: Readout and control of a Senis SENM3Dx 3D Hall sensor controller over EtherCAT: field and temperature values, validity, filtering, gain and channel commands through the device handshake, status flags, and offline detection.

### Modified Capabilities

- `code-style`: the unit tests also cover the SENM3Dx block.

## Impact

- **Library source:** new folder `Senm3dx/` under `libMBIDivB/MBIDivB/` (block, Cmd/Cfg/Status structures, state enum); `FB_MovingAverage` and NaN helpers in `Common/`; `FB_AnalogInputBase` refactored onto `FB_MovingAverage`; `GVL_Param.AI_FILTER_MAX_LENGTH` now also sizes the SENM3Dx averages (header comment updated).
- **Tests:** new TcUnit test block driving the block's linked inputs as a simulated device; `PRG_EXAMPLE` and `tools/ads_example.py` gain a simulated SENM3Dx instance.
- **Documentation:** README section on installing the ESI and linking the box (process data, `State`, `WcState`), and the handshake behavior seen from the client.
- **Device side:** none. The block uses the controller's interface as specified in the controller repository (`docs/twincat-integration.md`, `ethercat-interface` spec, 33 B in / 6 B out). The ESI `SENM3DX.xml` must be installed on the engineering PC.
- **Experiment projects:** none affected until they upgrade to 1.2.0.
