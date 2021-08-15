# FluidNC Motor Setup

### Status

This document is incomplete and evolving daily.

### stepstick:

- step 
- direction
- disable: This is used if your controller uses individual disable pins for each driver. Most basic controllers use a common disable pin for all drivers and that is set elsewherew in the config file.
- ms1: This is used to set a voltage to the MS1 pin of the stepstick driver socket. You should specify the active state. This is the state that the pin will be set to. This is typically used to set the microstepping level. Most basic controllers do not route this pin to the controller and use a jumper instead. Example **ms3: i2so.3:high**
- ms2: see MS1
- ms3: see MS1
- reset: 

example

```yaml
    motor0:
      stepstick:
        step: I2SO.5
        direction: I2SO.4
        disable: gpio.16:low
        ms1: NO_PIN
        ms2: NO_PIN
        ms3: I2SO.6
        reset: NO_PIN
```



### tmc_2130

example

```yaml
    motor0:
      tmc_2130:
        cs: i2so.3
        r_sense: 0.110
        run_current: 0.250
        hold_current: 0.250
        microsteps: 256
        stallguard: 0
        stallguardDebugMode: false
        toff_disable: 0
        toff_stealthchop: 5
        toff_coolstep: 3
        run_mode: StealthChop
        homing_mode: StealthChop
        use_enable: false
        step: I2SO.2
        direction: I2SO.1
        disable: I2SO.0
```



 