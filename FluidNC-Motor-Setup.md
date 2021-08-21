# [FluidNC](https://github.com/bdring/Grbl_Esp32/wiki/FluidNC---About) Motor Setup

### Status

This document is incomplete and evolving daily.

### stepping:

This is an important section for the motors. 

- engine: This is the method the steps are generated in firmware. The supports types are **RMT**, **I2SO_STATIC** and **I2SO_STREAM**. RMT only works with native ESP32 gpio pins. The I2S types only work with I2SO pins. All of your step pins must match the stepping/engine type you have.
- idle_ms:
- pulse_us:
- dir_delay_us:
- disable_delay_ms:

config file example

```yaml
stepping:
  engine: I2S_static
  idle_ms: 250
  pulse_us: 2
  dir_delay_us: 1
  disable_delay_us: 0
```   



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

- **cs:** Chip select pin
- **r_sense:** This is the value of the current sense resistor used with the driver. This is needed to set the current. The values on plug in TMC2130 modules is usually 0.110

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


### tmc_2209:

Only put **uart:** under the first motor.

```yaml
  x:
    steps_per_mm: 800.000
    max_rate: 5000.000
    acceleration: 100.000
    max_travel: 300.000
    soft_limits: false
    homing:
      cycle: 1
      positive_direction: false
      mpos: 150.000
      feed_rate: 100.000
      seek_rate: 200.000
      debounce_ms: 500
      seek_scaler: 1.100
      feed_scaler: 1.100

    motor0:
      limit_neg: NO_PIN
      limit_pos: gpio.35
      limit_all: NO_PIN
      hard_limits: false
      pulloff: 1.000
      tmc_2209:
        uart:
          txd_pin: gpio.21
          rxd_pin: gpio.22
          rts_pin: NO_PIN
          cts_pin: NO_PIN
          baud: 115200
          mode: 8N1

        r_sense: 0.110
        run_current: 0.500
        hold_current: 0.500
        microsteps: 16
        stallguard: 0
        stallguardDebugMode: false
        toff_disable: 0
        toff_stealthchop: 5
        toff_coolstep: 3
        run_mode: StealthChop
        homing_mode: StealthChop
        use_enable: false
        step: gpio.26
        direction: gpio.27
        disable: NO_PIN
```
 