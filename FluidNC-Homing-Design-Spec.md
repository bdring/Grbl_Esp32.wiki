# FluidNC Homing Design Spec

This is a working document to plan the YAML format and firmware.



## Single Rail Axis

- **Description:** A common single motor axis.
- **Justification:** Most machines have at least one of these axes.
- **Squaring:** N/A
- **Switch offset compensation:** N/A
- **YAML Format:** 
  - **Proposal by wmb:** The switch is defined underneath the first and only rail.

  - **Proposal by BJD:** Switch and pulloff are defined under rails. While I don't think the endstops level is needed, it really helps the YAML readability.

    - **Homing Type Detection:** Only rail0 has a motor.
    - **Machine requirements:**  At least one switch.
    - **Switch Inputs:** The rail0 switch inputs. rail1 switches are ignored.
    - **Pulloff:** The value under rail0 is used. Rail1 will have a default value and that will be ignored. 
    - **Squaring Compensation:** N/A
    - **Examples for testing**:

    ```yaml
    # Single Rail Axis
    x:
    
      homing: # (no endstops or pulloffs)
    
      rail0:
        endstops:
          limit_neg: NO_PIN
          limit_pos: gpio.17:low:pu
          limit_all: NO_PIN
          hard_limits: false
          pulloff: 1.00
        stepstick:
          step: gpio.12
          direction: gpio.14
     
      rail1:
        endstops:
          limit_neg: NO_PIN
          limit_pos: gpio.NO_PIN
          limit_all: NO_PIN
          hard_limits: false
          pulloff: 1.00
        stepstick:
          step: gpio.12
          direction: gpio.14
    
    ```

    




## Dual Rail Dual Switch Single Pin Axis

- **Description:** There is a homing switch for each rail, but they are wired in series or parallel to to a single input pin.
- **Justification:** This uses the fewest input pins. The majority of known existing Grbl_ESP32 machines with dual motor axes use this style.
- **Squaring:** This is done via the standard 3 touch method in Grbl_ESP32.
- **Switch offset compensation:** This is needed for machines where the switches are not square. With this method, it could be done in the regular homing because each side does independent final touch and pulloff
- **YAML Format:** 
  - **Proposal by wmb:** The switch is defined underneath the first rail.  The pulloff value, if common to both rails, is defined underneath the first rail.  If there is a separate pulloff value for each rail, a pulloff value is defined underneath each rail.  Note that the first case - common pulloff value - could also be expressed by providing the same value underneath each of the two rails.

  - **Proposal by BJD:** Switch and pulloff are defined under rails. 

    - **Homing Type Detection:** If rail0 and rail1 have motors. If only rail1 has switch inputs.
    - **Machine Requirements:** Must have switches on both rails, but wired to to switch inputs on one rail.
    - **Switch Inputs:** One switch input. 
    - **Pulloff:** The pulloff for each rail uses it own pulloff. If you want a common pulloff define the same pulloff values. 
    - **Squaring Compensation:** Yes, always used, but may be the same.
    - **Examples for testing**:

    ```yaml
    # Dual Rail Dual Switch Single Pin Axis
    x:
      homing: #(no endstops or pulloff)
        
      rail0:
        endstops:
          limit_neg: NO_PIN
          limit_pos: gpio.17:low:pu
          limit_all: NO_PIN
          hard_limits: false
          pulloff: 1.00
        stepstick
          step: gpio.12
          direction: gpio.14
          
      rail1:
        endstops:
          limit_neg: NO_PIN
          limit_pos: NO_PIN
          limit_all: NO_PIN
          hard_limits: false
          pulloff: 1.25
        stepstick:
          step: gpio.12
          direction: gpio.14
    ```

    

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

  - **Proposal by BJD:** Switch and pulloff are defined under rails. 

    - **Homing Type Detection:** If rail0 and rail1 have motors and rail0 and rail1 have switch inputs

    - **Machine Requirements:** Each rail must have switches. They must be wired to switch inputs defined for that rail.

    - **Switch Inputs:** Minimum of 1 per rail

    - **Pulloff:** The pulloff for each rail uses it own pulloff. If you want a common pulloff define the same pulloff values. 

    - **Squaring Compensation:** Yes, always used, but may be the same, resulting in no compensation

    - **Examples for testing**:

      ```yaml
      # Dual Rail Dual Switch Input Axis (Stress Free)
        x:
      
          homing: # (no endstops or pulloff)
          
          rail0:
            endstops:
              limit_neg: NO_PIN
              limit_pos: gpio.17:low:pu
              limit_all: NO_PIN
              hard_limits: false
              pulloff: 1.00
            stepstick:
              step: gpio.12
              direction: gpio.14
      
          rail1:
            endstops:
              limit_neg: NO_PIN
              limit_pos: gpio.17:low:pu
              limit_all: NO_PIN
              hard_limits: false
              pulloff: 1.25
            stepstick:
              step: gpio.12
              direction: gpio.14
      ```

      .

