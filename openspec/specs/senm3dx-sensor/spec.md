# senm3dx-sensor Specification

## Purpose

Reads a Senis SENM3Dx 3D Hall sensor controller over EtherCAT and controls it: field and temperature values with their validity, filtered values, gain and channel commands through the device's command handshake, device status, and detection of an offline device or missing sensor.

## Requirements

### Requirement: Linked process data
The block SHALL take every input and output entry of the controller's process data (33 bytes in, 6 bytes out, as defined by the controller's ESI) and the EtherCAT state and working counter state of the box as linkable variables, one variable per entry. Each variable SHALL be named like its entry, except that an output entry whose name also exists as an input entry SHALL get the prefix `Set`.

#### Scenario: Linking in XAE
- **WHEN** an instance is linked to a SENM3DX box imported from the controller's ESI
- **THEN** each input entry and the output entries `CmdMask` and `CmdCounter` link to the block variable of the same name, the output entries `GainX`, `GainY`, `GainZ` and `ChannelEnable` to `SetGainX`, `SetGainY`, `SetGainZ` and `SetChannelEnable`, all without size or type mismatch, and the box's `State` and `WcState` link to their own variables

### Requirement: Field and temperature values
`Status.FieldXMt`, `Status.FieldYMt`, `Status.FieldZMt` (mT) and `Status.TemperatureC` (°C) SHALL equal the values in the device's input image of the same cycle, including NaN, while the device is online.

#### Scenario: Valid sample
- **WHEN** the device reports FieldX = 12.5 and Temperature = 23.1 with DataValid set
- **THEN** `Status.FieldXMt` is 12.5 and `Status.TemperatureC` is 23.1 in the same cycle

#### Scenario: Axis off
- **WHEN** the device reports FieldY as NaN because channel Y is off
- **THEN** `Status.FieldYMt` is NaN

### Requirement: Data validity
`Status.DataValid` SHALL be TRUE only while the device is online and its DataValid flag is set.

#### Scenario: Gain switch
- **WHEN** the device clears DataValid for a few samples during a gain switch
- **THEN** `Status.DataValid` is FALSE for those cycles and the state does not change

### Requirement: Values while offline
While the device is offline, every field and temperature value in `Status`, filtered or not, SHALL be NaN and `Status.DataValid` SHALL be FALSE, so that a frozen input image never shows as live data.

#### Scenario: Frozen image
- **WHEN** the device's SampleCounter stops changing while its last image still has DataValid set and finite values
- **THEN** once the device is detected offline, all values in `Status` are NaN and `Status.DataValid` is FALSE

### Requirement: Moving average
`Status.FieldXFilteredMt`, `FieldYFilteredMt`, `FieldZFilteredMt` and `TemperatureFilteredC` SHALL each be the mean of the last `Cfg.FilterSize` valid, non-NaN samples of the corresponding value since the last restart of that average, or of all such samples if fewer exist. Without any such sample, the filtered value SHALL be NaN. Invalid samples SHALL neither contribute nor restart the average.

#### Scenario: Constant field
- **WHEN** the field X is constant at 5.0 mT with valid samples for more than `Cfg.FilterSize` cycles
- **THEN** `Status.FieldXFilteredMt` is 5.0

#### Scenario: Single invalid sample
- **WHEN** one sample in a run of valid 5.0 mT samples is invalid with FieldX NaN
- **THEN** `Status.FieldXFilteredMt` stays 5.0

### Requirement: Filter size
`Cfg.FilterSize` SHALL be live, default to 50 and be limited to 1 up to the library's maximum moving-average length, the same limit as for the analog input blocks; a value outside SHALL be replaced by the nearest limit in `Cfg`. A change SHALL restart all four averages.

#### Scenario: Filter size zero
- **WHEN** `Cfg.FilterSize` is written as 0
- **THEN** the averages use size 1 and `Cfg.FilterSize` reads 1

### Requirement: Average restart on setting change
The average of a field axis SHALL restart when that axis's gain or channel enable in effect changes, whoever changed it. All four averages SHALL restart when the device goes offline or the sensor stops being operational.

#### Scenario: Gain change on Y
- **WHEN** the Y gain in effect changes from ±20 mT to ±400 mT
- **THEN** `Status.FieldYFilteredMt` is computed only from valid samples after the change, and the X, Z and temperature averages continue unchanged

### Requirement: Settings in effect visible
`Status` SHALL show, per axis X/Y/Z, the gain code in effect (0-3), the corresponding range in mT (20, 40, 400, 4000) and whether the channel is enabled, as reported by the device, including changes made at the controller's front panel.

#### Scenario: Panel change
- **WHEN** the gain of axis Z is changed at the front panel to code 2
- **THEN** `Status.GainCodeZ` reads 2 and `Status.RangeZMt` reads 400, without a client command

### Requirement: Device status flags
`Status` SHALL show the device's flags SensorOperational, CalValid, CalCorrupt, AsicEepromInvalid and Overrange as BOOL members, and the raw counts of X, Y, Z and temperature. Overrange and the calibration and EEPROM flags SHALL NOT set `Status.Error`.

#### Scenario: Overrange
- **WHEN** the device sets its Overrange flag
- **THEN** `Status.Overrange` is TRUE and `Status.Error` stays FALSE

#### Scenario: Corrupt calibration
- **WHEN** the device reports CalCorrupt
- **THEN** `Status.CalCorrupt` is TRUE, `Status.CalValid` is FALSE and `Status.Error` stays FALSE

### Requirement: Offline detection
The block SHALL treat the device as offline while the box is not in OP, while its working counter state reports an error, or once the SampleCounter has not changed for 20 ms (rounded up to whole cycles, at least one cycle). The state SHALL then be OFFLINE with a condition error naming the cause.

#### Scenario: Stagnant counter on a 1 ms task
- **WHEN** the box stays in OP but SampleCounter is unchanged for 20 consecutive 1 ms cycles
- **THEN** the state is OFFLINE, `Status.Error` is TRUE and `Status.ErrorText` names the stagnant sample counter

#### Scenario: Box in SAFEOP
- **WHEN** the box is in SAFEOP while SampleCounter still advances
- **THEN** the state is OFFLINE and `Status.ErrorText` names the EtherCAT state

#### Scenario: Recovery
- **WHEN** the box is back in OP without working counter error and SampleCounter advances again
- **THEN** the offline error clears by itself

### Requirement: Sensor not operational
While the device is online but its SensorOperational flag is not set, the state SHALL be NO_SENSOR with a condition error saying the sensor is not operational.

#### Scenario: Sensor unplugged
- **WHEN** the device reports SensorOperational = 0
- **THEN** the state is NO_SENSOR, `Status.Error` is TRUE, and the field values are NaN as sent by the device

### Requirement: Apply command
`Cmd.Apply` and the method `Apply()` SHALL send `Cfg.RangeXMt`, `RangeYMt`, `RangeZMt`, `EnableX`, `EnableY` and `EnableZ` to the device as one command through the device's handshake. The command SHALL select only the fields whose requested value differs from the value in effect. While the device has not acknowledged, the state SHALL be APPLYING, then READY.

#### Scenario: Change Y range
- **WHEN** the Y range in effect is 20 mT, the client writes `Cfg.RangeYMt := 400` and `Cmd.Apply := TRUE`, and waits until the state is READY
- **THEN** only the Y gain was selected in the command, `Status.RangeYMt` reads 400 and `Status.Error` is FALSE

#### Scenario: Flag cleared on acceptance
- **WHEN** a client writes `Cmd.Apply := TRUE` while the state is READY and polls until the flag reads FALSE
- **THEN** the state reads APPLYING or, if the device has already acknowledged, READY

### Requirement: Nothing to apply
An accepted Apply whose requested values all equal the values in effect SHALL complete without sending a command to the device, leaving the state READY.

#### Scenario: Repeated Apply
- **WHEN** Apply is issued twice with an unchanged `Cfg`
- **THEN** the second Apply sends no command and the state stays READY

### Requirement: Apply rejected
An Apply SHALL be rejected, sending nothing, if a requested range is not 20, 40, 400 or 4000 mT, or the state is not READY. The error text SHALL name the command and the reason.

#### Scenario: Invalid range
- **WHEN** a client writes `Cfg.RangeXMt := 100` and `Cmd.Apply := TRUE`
- **THEN** no command is sent, `Status.Error` is TRUE and `Status.ErrorText` names `RangeXMt` and the valid values

#### Scenario: Apply while offline
- **WHEN** Apply is issued while the state is OFFLINE
- **THEN** no command is sent and `Status.ErrorText` names the state

#### Scenario: Apply while applying
- **WHEN** Apply is issued while the state is APPLYING
- **THEN** it is rejected and the outstanding command continues

### Requirement: Apply failure
An Apply SHALL fail with a command error if the device acknowledges with its CmdError flag set, if no acknowledge arrives within 500 ms, or if the device goes offline or the sensor stops being operational before the acknowledge. `Status` SHALL then show the settings actually in effect.

#### Scenario: Device reports error
- **WHEN** the device acknowledges an Apply with CmdError set
- **THEN** the state returns to READY, `Status.Error` is TRUE, `Status.ErrorText` says the device rejected the command, and the error stays until the next accepted command

#### Scenario: No acknowledge
- **WHEN** the device does not acknowledge an Apply within 500 ms
- **THEN** the block leaves APPLYING with `Status.ErrorText` naming the missing acknowledge

### Requirement: No unrequested commands
The block SHALL send a command to the device only as the result of an accepted Apply: not at PLC start, not when the device comes online again, and not when the settings in effect differ from `Cfg`. Configuration SHALL NOT be retained across PLC restarts.

#### Scenario: PLC restart
- **WHEN** the PLC starts while the device is online with Y at ±400 mT and `Cfg.RangeYMt` is at its default
- **THEN** the Y gain stays at ±400 mT and `Status.RangeYMt` reads 400

#### Scenario: Controller reboot
- **WHEN** the controller reboots and comes online with the sensor's power-up gains
- **THEN** the block reports those gains and sends no command

### Requirement: Configuration defaults
After a PLC start, `Cfg.RangeXMt`, `RangeYMt` and `RangeZMt` SHALL be 4000, `Cfg.EnableX`, `EnableY` and `EnableZ` TRUE, and `Cfg.FilterSize` 50.

#### Scenario: Defaults
- **WHEN** the PLC starts
- **THEN** `Cfg` holds ranges of 4000 mT, all channels enabled and filter size 50
