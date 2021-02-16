This is the template for a YAML file to store the configuration of a machine. This will be used in the next generation of Grbl_ESP32. This will change many times before we are done.

```yaml
name: yaml_template
board: my_controller

laser_mode: true

i2so:
  bck: gpio.22
  ws: gpio.17
  data: gpio.21
defaults:
  steppers:
    reset: gpio.19
    pulse: 4
axes:
  number_axis: 3
  x:
    steps_per_mm: 800
    max_rate: 2000
    acceleration: 25
    max_travel: 1000
    home_mpos: 10

    gang1:
      endstop: 
        dual: gpio.33:low     # or: positive: gpio.33:low, negative: gpio.34:low

      tmc_2130:
        step: gpio.4
        direction: gpio.16
        run_current: 1.0
        hold_current: 0.25
        microsteps: 255
        stallguard: 0
  y:
    limit: gpio.32:low

    stepstick:
      direction: i2so.4
      step: i2so.5
      ms3: i2so.6
      disable: i2so.7
  z:
    servo:
    pin: gpio.27
    spmm: 100
    max-rate: 5000
    acceleration: 100
    travel: 100

spindle:
  pwm:
    output: gpio.17
    enable: gpio.22

coolant:
  mist: gpio.21
  flood: gpio.16

probe: gpio.32

control:
  door: gpio.35:low
  reset: gpio.34:low
  feed-hold: gpio.36:low
  cycle-start: gpio.39:low

report:
  status-mask: 1
  inches: off
  
gcode:
  junction-deviation: 0.01
  arc-tolerance: 0.002
  laser-mode: off
```