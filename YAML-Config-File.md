This is the template for a YAML file to store the configuration of a machine. This will be used in the next generation of Grbl_ESP32. This will change many times before we are done.

```yaml
name: yaml_template
board: "My Controller"

step_type: rmt
dir_delay_microseconds: 1
pulse_microseconds: 2
disable_delay_us: 0

arc_tolerance: 0.002
junction_deviation: 0.01
homing_init_lock: false
laser_mode: true

report_inches: false
verbose_errors: true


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
  shared_stepper_disable: gpio.16

  x:
    steps_per_mm: 800
    max_rate: 2000
    acceleration: 25
    max_travel: 1000
    home_mpos: 10

    gang0:
      endstop: 
        dual: gpio.33:low     # or: positive: gpio.33:low, negative: gpio.34:low

      tmc_2130:
        step: gpio.4
        direction: gpio.16
        run_current: 1.0
        hold_current: 0.25
        microsteps: 255
        stallguard: 0
    gang1:
      null_motor:
  y:
    limit: gpio.32:low

    gang0:
      stepstick:
        direction: i2so.4
        step: i2so.5
        ms3: i2so.6
        disable: i2so.7
  z:
    gang0:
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

communications:
  user_password: 'aap'        # What are we going to do with this...
  admin_password: 'aardvark'  # What are we going to do with this...
  
  telnet_enable: true
  telnet_port: 21

  http_enable: true
  http_port: 80

  hostname: 'grbl_esp32'

  bluetooth:
    name: 'grbl_esp32'

  wifi_ap:
    ssid: 'grbl_esp32'
    password: 'mill this'
    ip: 10.0.0.1
    gateway: 10.0.0.1             # what's the purpose of this? Should be IP right?
    netmask: 255.255.255.0
    channel: 3

  wifi_sta:
    ssid: 'home'
    password: 'goto start'
    ip: 10.0.0.1
    gateway: 10.0.0.1
    netmask: 255.255.255.0

```
Global Items


| Key                    | Type    | Range                                | Default | Description                             |
| ---------------------- | ------- | ------------------------------------ | ------- | --------------------------------------- |
| name                   | String  |                                      | (empty) | A name for the configuration            |
| board                  | String  |                                      | (empty) | The name of the controller board        |
| step_type              | Enum    | Timed, RMT, I2S_static or I2S_stream | RMT     | How the steps are generated in hardware |
| pulse_microseconds     | int     |                                      | 3       | The length of a step pulse              |
| dir_delay_microseconds | int     |                                      | 0       |                                         |
| disable_delay_us       | int     |                                      | 0       |                                         |
| idle_time              | uint8_t | 0-255                                | 255     |                                         |
| arc_tolerance          | float   |                                      | 0.002   | How closely to follow an arc profile    |
| junction_deviation     | float   |                                      | 0.01    |                                         |
| laser_mode             | bool    | true, false                          | false   |                                         |
| homing_init_lock       | bool    |                                      | false   |                                         |
|                        |         |                                      |         |                                         |
| report_inches          | bool    |                                      | false   |                                         |
| verbose_errors         | bool    |                                      | false   |                                         |
|                        |         |                                      |         |                                         |
|                        |         |                                      |         |                                         |

Axes

| Key                    |      |       |           |      | Type | Range | Default | Description                              |
| ---------------------- | ---- | ----- | --------- | ---- | ---- | ----- | ------- | ---------------------------------------- |
| number_axis            |      |       |           |      | int  | 3-6   | 3       |                                          |
| shared_stepper_disable |      |       |           |      | Pin  |       |         | A pin that disables multiple motors      |
|                        | x    |       |           |      |      |       |         |                                          |
|                        |      | gang0 |           |      |      |       |         | first motor of axis                      |
|                        |      |       | endstop   |      |      |       |         |                                          |
|                        |      |       |           | dual | Pin  |       |         | an end stop used for both ends of travel |
|                        |      |       | stepstick |      |      |       |         |                                          |
|                        |      |       |           |      |      |       |         |                                          |
|                        |      |       |           |      |      |       |         |                                          |

