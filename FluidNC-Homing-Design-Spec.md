# FluidNC Homing Design Spec

This is a working document to plan the YAML format and firmware.



## Single Motor Axis

- **Description:** A common single motor axis.
- **Justification:** Most machines have at least one of these axes.
- **Squaring:** N/A
- **Switch offset compensation:** N/A
- **YAML Format:** 
  
- **Proposal by BJD:** Switch and pulloff are defined under motors. The endstops level will be eliminated. The gangX key word will be changed to motorX.
  
  - **Homing Type Detection:** Only motor0 has a motor defined.
    - **Machine requirements:**  At least one switch.
    - **Switch Inputs:** The motor0 switch inputs. motor1 switches are ignored.
    - **Pulloff:** The value under motor0 is used. motor1 will have a default value and that will be ignored. 
    - **Squaring Compensation:** N/A
    - **Examples for testing**:
  
  ```yaml
    # Single Motor Axis
    x:
    
      homing: # (no endstops or pulloffs)
    
     motor0:
        endstops:
          limit_neg: NO_PIN
          limit_pos: gpio.17:low:pu
          limit_all: NO_PIN
          hard_limits: false
          pulloff: 1.00
        stepstick:
          step: gpio.12
          direction: gpio.14
     
    motor1:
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
  
  




## Dual Motor Dual Switch Single Pin Axis

- **Description:** There is a homing switch for each motor, but they are wired in series or parallel to to a single input pin.
- **Justification:** This uses the fewest input pins. The majority of known existing Grbl_ESP32 machines with dual motor axes use this style.
- **Squaring:** This is done via the standard 3 touch method in Grbl_ESP32.
- **Switch offset compensation:** This is needed for machines where the switches are not square. With this method, it could be done in the regular homing because each side does independent final touch and pulloff
- **YAML Format:** 
  - **Proposal by wmb:** The switch is defined underneath the first motor.  The pulloff value, if common to both motors, is defined underneath the first motor.  If there is a separate pulloff value for each motor, a pulloff value is defined underneath each motor.  Note that the first case - common pulloff value - could also be expressed by providing the same value underneath each of the two motors.

  - **Proposal by BJD:** Switch and pulloff are defined under motors. 

    - **Homing Type Detection:** If motor0 and motor1 have motors. If only motor1 has switch inputs.
    - **Machine Requirements:** Must have switches on both motors, but wired to to switch inputs on one motor.
    - **Switch Inputs:** One switch input. 
    - **Pulloff:** The pulloff for each motor uses it own pulloff. If you want a common pulloff define the same pulloff values. 
    - **Squaring Compensation:** Yes, always used, but may be the same.
    - **Examples for testing**:

    ```yaml
    # Dual Motor Dual Switch Single Pin Axis
    x:
      homing: #(no endstops or pulloff)
        
     motor0:
        endstops:
          limit_neg: NO_PIN
          limit_pos: gpio.17:low:pu
          limit_all: NO_PIN
          hard_limits: false
          pulloff: 1.00
        stepstick
          step: gpio.12
          direction: gpio.14
          
    motor1:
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

    

## Dual motor Single Switch Axis

- **Description:** There is a homing switch on only one of the motors of a pair.
- **Justification:** This uses the least input pins and the fewest switches.
- **Squaring:** Not possible.  The homing motion will continue until the switch on the one motor is hit, regardless of whether that introduces skew.  This configuration is not recommended.
- **Switch offset compensation:** Not possible.
- **YAML Format:** 
  - **Proposal by wmb:** The switch is defined underneath the second motor and the first motor has no switch.  The common pulloff value is defined underneath the second motor.

## Dual Motor Dual Switch Input Axis (Stress Free)

- **Description:** There is a homing switch for each motor. They are wired to independent inputs.
- **Justification:** This is required for stress free homing.
- **Squaring:** Both motors move at the same time during all cycles. If the machine starts out square, it never gets pushed out of square.
- **Switch offset compensation:** This is needed for machines where the switches are not square. This method cannot be done with the current code. A post home move or changes to the stepper engine are needed.
- **YAML Format:** 
  - **Proposal by wmb:** The two switches are defined underneath the two motors.  A pulloff value can be defined underneath each motor, in which case each will have a separate pulloff value.  If there is only one pulloff value that applies to both motors, it must be underneath the first motor.

  - **Proposal by BJD:** Switch and pulloff are defined under motors. 

    - **Homing Type Detection:** If motor0 and motor1 have motors and motor0 and motor1 have switch inputs

    - **Machine Requirements:** Each motor must have switches. They must be wired to switch inputs defined for that motor.

    - **Switch Inputs:** Minimum of 1 per motor

    - **Pulloff:** The pulloff for each motor uses it own pulloff. If you want a common pulloff define the same pulloff values. 

    - **Squaring Compensation:** Yes, always used, but may be the same, resulting in no compensation

    - **Examples for testing**:

      ```yaml
      # Dual Motor Dual Switch Input Axis (Stress Free)
        x:
      
          homing: # (no endstops or pulloff)
          
         motor0:
            endstops:
              limit_neg: NO_PIN
              limit_pos: gpio.17:low:pu
              limit_all: NO_PIN
              hard_limits: false
              pulloff: 1.00
            stepstick:
              step: gpio.12
              direction: gpio.14
      
        motor1:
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

