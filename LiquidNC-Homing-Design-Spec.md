# LiquidNC Homing Design Spec

This is a working document to plan the YAML format and firmware.



## Single Rail Axis

- **Description:** A common single motor axis.
- **Justification:** Most machines have at least one of these axes.
- **Squaring:** N/A
- **Switch offset compensation:** N/A
- **YAML Format:** TBD



## Dual Rail Single Switch Input Axis

- **Description:** There is a homing switch for each rail, but they are wired in series or parallel to to a single input.
- **Justification:** This uses the least input pins. The majority of known existing Grbl_ESP32 machines with dual motor axes use this style.
- **Squaring:** This is done via the standard 3 touch method in Grbl_ESP32.
- **Switch offset compensation:** This is needed for machines where the switches are not square. With this method, it could be done in the regular homing because each side does independent final touch and pulloff
- **YAML Format:** TBD

## Dual Rail Dual Switch Input Axis (Stress Free)

- **Description:** There is a homing switch for each rail. They are wired to independent inputs.
- **Justification:** This is required for stress free homing.
- **Squaring:** Both rails move at the same time during all cycles. If the machine starts out square, it never gets pushed out of square.
- **Switch offset compensation:** This is needed for machines where the switches are not square. This method cannot be done with the current code. A post home move or changes to the stepper engine are needed.
- **YAML Format:** TBD

