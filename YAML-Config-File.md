(The next generation of) Grbl_Esp32 is configured (adapted to a particular machine) at
run-time by reading a config file from the local file system.
The config file is a text file that contains a hierarchical
description of which machine features are present, the assignment
of controller pins to those features, and other parameters that
affect the machine behavior.

The name of the config file is given by the setting **$Config/Filename**.  Its default value is "config.yaml",
but you can change it to another name.

If an error occurs when processing the config file, Grbl_Esp32 will fall back to a rudimentary "safe" configuration so you
can interact with the system to fix problems.

### Uploading

You can upload a config file over WiFi by using the file upload button in the ESP3D tab.

<img src="https://github.com/bdring/Grbl_Esp32/wiki/images/webui_localfs_upload_btn.png" width="400">

If you upload a file named "config.yaml" into the root folder of the local file system,
Grbl_Esp32 will use it with no additional setup required.  If you want to use a different name, you will have to change the
**$Config/Filename** setting to the new name.

If you are using PlatformIO to develop Grbl_Esp32, another way to upload a config file is by editing the existing
file "Grbl_Esp32/data/config.yaml" then running the command `pio run -t uploadfs` from a PlatformIO terminal.
That will upload everything in the **Grbl_Esp32\data** folder of the firmware repo to the local file system. config.yaml is normally stored in that folder


### Example config.yaml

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
    homing:
      cycle: 2
      positive_direction: false
      mpos: 10.000
      feed_rate: 500.000
      seek_rate: 100.000
      debounce: 10
      pulloff: 1.000
      square: false
      search_scaler: 1.100
      locate_scaler: 5.000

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
    steps_per_mm: 800
    max_rate: 2000
    acceleration: 25
    max_travel: 1000
    homing:
      homing:
      cycle: 2
      positive_direction: false
      mpos: 10.000
      feed_rate: 500.000
      seek_rate: 100.000
      debounce: 10
      pulloff: 1.000
      square: false
      search_scaler: 1.100
      locate_scaler: 5.000

    gang0:
      endstops:
        dual: gpio.4:low:pu
      stepstick:
        direction: gpio.15
        step: gpio.26
    gang1:
      null_motor:

  z:
    steps_per_mm: 800
    max_rate: 2000
    acceleration: 25
    max_travel: 1000
    homing:
      homing:
      cycle: 1
      positive_direction: false
      mpos: 10.000
      feed_rate: 500.000
      seek_rate: 100.000
      debounce: 10
      pulloff: 1.000
      square: false
      search_scaler: 1.100
      locate_scaler: 5.000

    gang0:
      endstops:
        dual: gpio.16:low:pu
      stepstick:
        direction: gpio.33
        step: gpio.27
    gang1:
      null_motor:


PWM:
  min_rpm: 0
  max_rpm: 1000
  pwm_freq: 5000
  pwm_off: 0.000
  pwm_min: 0.000
  pwm_max: 100.000
  invert_pwm: false
  output_pin: gpio.2
  enable_pin: gpio.22
  direction_pin: NO_PIN
  enable_off_with_zero_speed: false
  spinup_delay_ms: 0
  spindown_delay_ms: 0

coolant:
  mist: gpio.21
  flood: gpio.16

probe: gpio.32

control:
  door: gpio.35:low
  reset: gpio.34:low
  feed_hold: gpio.36:low
  cycle_start: gpio.39:low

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

### Configuring GPIO

You must assign a pin number and attributes to each pin used in your configuration. Grbl_ESP32 will know the basic input vs. output requirement based the the feature it is assigned to. For example, it knows that GPIO assigned to a limit switch will always be an input. There are a few attributes for each type of pin. Each attribute has a default state, so they are all optional. Each attribute is preceded with a colon. They can be used in any order. They are not case sensitive. For consistency, ease of reading and reduction of scolding, we recommend using lowercase.

#### Pin Numbers

There are currently two types of pins that can be used, **gpio** and **i2s0**. You specify a pin with the type, followed by a period, followed by the pin number. For example, **gpio.14** or **i2s0.24**

-  **gpio** These are native ESP32 pins. There are quite flexible and can be used for most features.
- **i2s0** These are on external I2S chips. They are output only and cannot be used for advanced things like PWM. They are only available on controller hardware that implements them, like the 6 Pack.

### Input Pin Attributes

- **Active state** Each input feature has an active state. For example, the active state of a switch would be when the switch is pushed. Depending on your switch type and wiring the switch may be connecting a low voltage (ground) or a logic high voltage to the CPU when the switch is pushed. You specify this in your configuration with the **high** or **low** attribute. Examples: **gpio:14:high** or **gpio.14:low** It will use the default of **high** if it is not specified.
-  **Pulling resistor** You can add a pull-up or pull-down resistor to input pins. This is done with the **pu** (pull-up) or **pd** (pull-down) attribute. Examples: **gpio.14:high:pd** or  **gpio.14:low:pu**. The default is no pulling resistor. The pin will be floating unless you have an external circuit that pulls it one way or the other.

### Output Pin Attributes

- Active state Each output feature has an active state. This usually means the feature is on. Depending on your circuitry, a low or high output signal will turn on the feature. You specify this in your configuration with the **high** or **low** attribute. Examples: **gpio:14:high** or **gpio.14:low** It will is the default of **high** if it is not specified

### PWMSpindle

```yaml
PWM:
  min_rpm: 0
  max_rpm: 1000
  pwm_freq: 5000
  pwm_off: 0.000
  pwm_min: 0.000
  pwm_max: 100.000
  invert_pwm: false
  output_pin: gpio.2
  enable_pin: gpio.22
  direction_pin: NO_PIN
  enable_off_with_zero_speed: false
  spinup_delay_ms: 0
  spindown_delay_ms: 0
```
pwm_off, pwm_min & pwm_max: These values represent the percent (0.0-100.0) on time.  pwm_max: 50.0 would mean the maximum on time would be 50% of each cycle.


