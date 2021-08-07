# FluidNC Homing Design Spec

This is a working document to plan the YAML format and firmware.



## Single Rail Axis

- **Description:** A common single motor axis.
- **Justification:** Most machines have at least one of these axes.
- **Squaring:** N/A
- **Switch offset compensation:** N/A
- **YAML Format:** 
  - **Proposal by wmb:** The switch is defined underneath the first and only rail.
  - **Proposal by BJD:** Endstops level of YAML is removed. Switch and pulloff are defined under rails. 
    - **Homing Type Detection:** If rail0 has a motor.
    - **Switch Inputs:** The rail0 switch inputs. rail1 switches are ignored.
    - **Pulloff:** The value under rail0 is used. Rail1 will have a default value and that will be ignored. 
    - **Squaring Compensation:** N/A
    - **Examples for testing**:
      - x
        - rail0
          - tbd
        - rail1
          - tbd




## Dual Rail Dual Switch Single Pin Axis

- **Description:** There is a homing switch for each rail, but they are wired in series or parallel to to a single input pin.
- **Justification:** This uses the fewest input pins. The majority of known existing Grbl_ESP32 machines with dual motor axes use this style.
- **Squaring:** This is done via the standard 3 touch method in Grbl_ESP32.
- **Switch offset compensation:** This is needed for machines where the switches are not square. With this method, it could be done in the regular homing because each side does independent final touch and pulloff
- **YAML Format:** 
  - **Proposal by wmb:** The switch is defined underneath the first rail.  The pulloff value, if common to both rails, is defined underneath the first rail.  If there is a separate pulloff value for each rail, a pulloff value is defined underneath each rail.  Note that the first case - common pulloff value - could also be expressed by providing the same value underneath each of the two rails.

## Dual Rail Single Switch Axis

- **Description:** There is a homing switch on only one of the rails of a pair.
- **Justification:** This uses the least input pins and the fewest switches.
- **Squaring:** Not possible.  The homing motion will continue until the switch on the one rail is hit, regardless of whether that introduces skew.  This configuration is not recommended.
- **Switch offset compensation:** Not possible.
- **YAML Format:** 
  - **Proposal by wmb:** The switch is defined underneath the second rail and the first rail has no switch.  The common pulloff value is defined underneath the second rail.

## Dual Rail Dual Switch Input Axis (Stress Free)

- **Description:** There is a homing switch for each rail. They are wired to independent inputs.
- **Justification:** This is required for stress free homing.
- **Squaring:** Both rails move at the same time during all cycles. If the machine starts out square, it never gets pushed out of square.
- **Switch offset compensation:** This is needed for machines where the switches are not square. This method cannot be done with the current code. A post home move or changes to the stepper engine are needed.
- **YAML Format:** 
  - **Proposal by wmb:** The two switches are defined underneath the two rails.  A pulloff value can be defined underneath each rail, in which case each will have a separate pulloff value.  If there is only one pulloff value that applies to both rails, it must be underneath the first rail.

