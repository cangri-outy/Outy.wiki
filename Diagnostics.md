# Diagnostics

OutyDS includes diagnostic tools for examining vehicle control units and diagnostic trouble codes.

**Warning:** Some diagnostic operations can modify vehicle data. Read each confirmation message carefully.

## 1. System diagnosis

Open Settings → Diagnostics → System Diagnosis.

The application provides:

- ECU system scanning
- Fast ECU list
- ECU information
- Freeze-frame and status information
- Diagnostic report copying
- Diagnostic report export

## 2. Diagnostic trouble codes (DTC)

DTCs are fault codes stored by vehicle control units.

OutyDS includes options to:

- Read trouble codes
- Display diagnostic information
- Clear trouble codes
- Copy reports
- Export reports

## 3. Before clearing codes

Always record the original codes before clearing anything.

Recommended procedure:

1. Connect to the vehicle.
2. Read the diagnostic codes.
3. Save or export the report.
4. Investigate the cause of each fault.
5. Repair the underlying issue.
6. Clear codes only when appropriate.
7. Scan again to check whether faults return.

Clearing a code does not repair the underlying problem.

## 4. ECU information

The ECU information function can be used to inspect information returned by available control units.

The returned information depends on vehicle compatibility.

## 5. PID scanner

OutyDS includes a PID scanning tool.

PID means Parameter ID.

The scanner is intended to examine supported vehicle parameters.

Available interface functions include:

- PID scanning
- PID profile information
- PID profile reset
- Result copying
- Result export

Not every PID is supported by every vehicle or ECU.

## 6. Advanced OBD console

The application includes an advanced OBD console.

It provides a manual command interface and diagnostic log.

This is an advanced feature.

Do not send commands unless you understand their purpose and their potential effects.

## 7. Calibration

The Advanced section includes calibration-related options.

These include automatic calibration reset and PID profile reset.

Treat these operations as advanced functions. Do not use them as routine troubleshooting steps.

## 8. Compatibility diagnosis

OutyDS includes a Compatibility Diagnostic function.

Use it to inspect the diagnostic compatibility information available from the connected vehicle.

## 9. Wheel mapping

The application includes a Wheel Mapping function associated with pressure testing.

Follow the on-screen instructions and use suitable equipment when carrying out this test.

## 10. Safety

Never clear faults simply to make warning lights disappear.

For safety-critical faults, consult a qualified technician or Mitsubishi service documentation.