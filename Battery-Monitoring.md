# Battery Monitoring

OutyDS includes several screens for monitoring the Mitsubishi Outlander PHEV high-voltage battery.

## 1. Battery overview

The Battery screen displays available battery information, including:

- State of charge (SOC)
- Battery health information
- Battery power
- Pack voltage
- Battery current
- Estimated capacity in Ah
- Battery temperature information where available

Readings depend on the vehicle data available through the OBD connection.

## 2. Battery capacity

OutyDS displays battery capacity in ampere-hours (Ah).

Capacity readings should be interpreted in context.

A displayed capacity is not automatically equivalent to a laboratory measurement of usable battery energy.

For meaningful comparisons:

- Use consistent measurement conditions.
- Record the date and battery temperature.
- Compare readings over time.
- Avoid drawing conclusions from a single measurement.

## 3. The 80 battery cells

The application contains a dedicated 80-cell display.

Available views include:

- Cell voltage
- Cell temperature
- Cell status
- Top view / X-ray visualization
- 3D visualization

The cell display helps identify differences between individual battery cells.

## 4. Cell voltage imbalance

Cell voltage differences can help identify potential battery imbalance.

OutyDS includes a cell imbalance threshold setting in millivolts (mV).

A high difference should be investigated rather than automatically interpreted as a failed cell.

Compare readings under similar battery conditions.

## 5. Battery modules (CMU)

The application includes a Module of Cells (CMU) voltage screen.

Use this screen to examine module-level readings when supported by the connected vehicle.

## 6. Battery capacity history – DBCAM

OutyDS includes a dedicated section called:

**Battery Capacity History (DBCAM)**

This section is intended to display historical battery capacity information.

Historical readings are useful for tracking changes over time.

A trend is generally more informative than an isolated reading.

## 7. Battery snapshots

The application includes Battery Snapshots (BMU).

Use the snapshot function to save a reading for later comparison.

The application also provides battery reporting and data export features.

## 8. Battery settings

Available configuration includes:

- Battery manufacturing date
- Nominal battery capacity (Ah)
- Cell imbalance alert threshold (mV)
- Battery-related alerts

Use the correct vehicle and battery information when configuring these values.

## 9. Important notes

- Cell voltage and temperature readings depend on available ECU data.
- Battery health estimates are not a substitute for a professional battery test.
- Do not change BMU or calibration values without understanding their effect.
- Never assume that a single low or high reading proves a battery defect.

For diagnostic procedures, see [[Diagnostics](https://github.com/camionagiu2022-bit/Outy/wiki/Diagnostics)](Diagnostics).