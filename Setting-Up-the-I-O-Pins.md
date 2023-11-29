# **Setting Up the I/O Pins**

ESP32 is a powerful processor, but it does not have a lot of I/O pins. There are enough pins to make a wide variety of useful CNC machines, but for any given machine, the assignment of pins to features must be chosen carefully. Some pins are preassigned to specfic functions like the serial port and SD card. A few of the pins can only be used for input, and still others have special meaning during startup; they can often be used for other purposes later, but you must take into account their special startup characteristics. Misusing a special pin could result in damage to the ESP32 or in unsafe machine operation. The next section details the special considerations.

Most I/O setup is done in a machine definition file. There are many such files, for shields that you can purchase, in the Machines/ subdirectory. The [Machine.h file](https://github.com/bdring/Grbl_Esp32/blob/main/Grbl_Esp32/src/Machine.h) selects a machine definition file via a #include statement. You can use a predefined machine definition file or make your own. The primary purpose of a machine definition file is to assign ESP32 I/O pins to functions like stepper control, spindle control, limit switches, and the like, but it can also, optionally, configure many other things, for example default feedrates. This page tells how to make your own machine definition file, with emphasis on the pin assignments.

_Note: All ESP32 I/O pins are 3.3V, not 5V tolerant, and the current capability is rather low. They cannot directly drive relays, solenoids, etc. In some cases they can directly drive optocouplers for external stepper drivers, but it is usually best to buffer them with an external chip or transistor. They can directly drive the control pins on "Pololu module" stepper drivers. You must not feed any 5V signals into an ESP32 input - limit switches and the like must use 3.3V signaling._

**Usable I/O pins**

- GPIO\_NUM\_2
  - Some dev boards have an LED on this. It does not work well as an input, because the LED affects the voltage on the pin.
  - [It must be either left unconnected/floating, or driven Low, in order to enter the serial bootloader.](https://github.com/espressif/esptool/wiki/ESP32-Boot-Mode-Selection)
  - I like to use it as the spindle pin. The LED gives a nice indication of the spindle on and PWM level.
- GPIO\_NUM\_4
- GPIO\_NUM\_5 - (Used by SD Card)
- GPIO\_NUM\_12
  - [If driven High, flash voltage (VDD\_SDIO) is 1.8V not default 3.3V. Has internal pull-down, so unconnected = Low = 3.3V. May prevent flashing and/or booting if 3.3V flash is used and this pin is pulled high, causing the flash to brownout. See the ESP32 datasheet for more details](https://github.com/espressif/esptool/wiki/ESP32-Boot-Mode-Selection)
- GPIO\_NUM\_13
- GPIO\_NUM\_14 (some pulses at boot)
- GPIO\_NUM\_15
  - Some pulses at boot
  - [If driven Low, silences boot messages printed by the ROM bootloader. Has an internal pull-up, so unconnected = High = normal output](https://github.com/espressif/esptool/wiki/ESP32-Boot-Mode-Selection)
- GPIO\_NUM\_16
- GPIO\_NUM\_17
- GPIO\_NUM\_18 - (Used by SD Card)
- GPIO\_NUM\_19 - (Used by SD Card)
- GPIO\_NUM\_21
- GPIO\_NUM\_22
- GPIO\_NUM\_23 - (Used by SD Card)
- GPIO\_NUM\_25
- GPIO\_NUM\_26
- GPIO\_NUM\_27
- GPIO\_NUM\_32
- GPIO\_NUM\_33

**Input Only (no pullup/pulldown)**

**If you do not have external pull up or pull down resistors. Do not use these pins!**

- GPIO\_NUM\_34
- GPIO\_NUM\_35
- GPIO\_NUM\_36
- GPIO\_NUM\_37 (not typically available)
- GPIO\_NUM\_38 (not typically available)
- GPIO\_NUM\_39

**Don't Use (or not recommended)**

- GPIO\_NUM\_0 - This is used for the bootloader
- GPIO\_NUM\_1 - Used for Serial Data
- GPIO\_NUM\_3 - Used for Serial Data
- GPIO\_NUM\_6 - Use for External Flash
- GPIO\_NUM\_7 - Use for External Flash
- GPIO\_NUM\_8 - Use for External Flash
- GPIO\_NUM\_9 - Use for External Flash
- GPIO\_NUM\_10 - Use for External Flash
- GPIO\_NUM\_11 - Use for External Flash
- GPIO\_NUM\_20 - This is not available on ESP32s
- GPIO\_NUM\_24 - This is not available on ESP32s
- GPIO\_NUM\_28 - This is not available on ESP32s
- GPIO\_NUM\_29 - This is not available on ESP32s
- GPIO\_NUM\_30 - This is not available on ESP32s
- GPIO\_NUM\_31 - This is not available on ESP32s

**Making Your Machine Definition File.**

If none of the predefined machine definition files in the Machines/ subdirectory is suitable for your machine, you can make your own. You could start from scratch, but it is probably easier to copy an existing file that is similar and edit it to reflect your changes. Choose a new filename that identifies your machine. The various predefined files can serve as examples for how to handle various situations like additional axes (Machines/foo\_6axis.h), external stepper drivers (Machines/external\_driver\_4x.h), Triaminic SPI drivers (spi\_daisy\_4axis.h), etc.

Having created a new machine definition file, you can use it by putting a line like this in machine.h:

#include "Machines/my\_machine.h"

**Optional Features affecting I/O Pins**

**SD Card**

The SD card uses 4 GPIO pins. They are currently only supported on the pins listed above. You can free up all these pins by commenting out #define ENABLE\_SD\_CARD in config.h (this is an example of a configuration choice that is not controlled by the machine definition file).

**Coolant**

Flood and Mist control are output signals that can be used to drive a relay circuit via a suitable external driver circuit on the shield. To use them, include lines like this in your machine definition file to choose the assigned pins.

#define COOLANT\_MIST\_PIN GPIO\_NUM\_21

#define COOLANT\_FLOOD\_PIN GPIO\_NUM\_25

You can define either pin, or both, or neither. If one of the pins is not defined, trying to use the corresponding feature will result in an invalid gcode error.

**Spindle**

To control a spindle, assign pins like this:

#define SPINDLE\_OUTPUT\_PIN GPIO\_NUM\_25

#define SPINDLE\_ENABLE\_PIN GPIO\_NUM\_22

#define SPINDLE\_DIR\_PIN GPIO\_NUM\_18

The most important one is SPINDLE\_OUTPUT\_PIN. If it is not defined, Grbl\_ESP32 will still behave like it has a spindle, but will not output a spindle signal. This can help with machines like pen plotters that don't use a spindle.

Spindle Enable and direction are typically not used on most machines, but can be enabled by assigning them a pin. If SPINDLE\_DIR\_PIN is not defined, the M4 command is not supported (except that, when Grbl is set for laser mode, M4 does not mean spindle direction, but rather motion-dependent laser power).

All spindles are variable speed. If you use an on/off spindle, just set the $30 max RPM setting to 1. That will mean any RPM will be full on.

**Number of Axes**

By default, Grbl\_ESP32 is set up for 3 axes, X, Y and Z. You can configure for more axes, up to 6, like this:

#ifdef N\_AXIS

#undef N\_AXIS

#endif

#define N\_AXIS 5

If your machine has fewer than 3 axes, do not set N\_AXIS, but instead leave it alone, to default to 3 axes, and do not define pins (see below) for the unused axes. Grbl will simply ignore (not output signals for) motions on axes that do not have pins.

**Step and Direction Pins**

Step and direction pins for stepper motors are assigned with lines like:

#define X\_STEP\_PIN GPIO\_NUM\_26

#define X\_DIRECTION\_PIN GPIO\_NUM\_16

#define Y\_STEP\_PIN GPIO\_NUM\_25

#define Y\_DIRECTION\_PIN GPIO\_NUM\_27

#define Z\_STEP\_PIN GPIO\_NUM\_17

#define Z\_DIRECTION\_PIN GPIO\_NUM\_14

You can free up pins for other uses by defining pins only for the axes that your machine actually uses. For any of the axes X, Y and Z where pins are not defined, Grbl will still accept GCode that refers to those axes, but will not output the signals. This could be used, for example, for hobby servo driven axes.

**Ganged Axes & Axis Squaring**

Many CNC machines use dual motors on one or more axes. For example, a gantry machine often has a separate motor on each side of the moving gantry, the two motors normally moving in unison. In some cases you can gang these in hardware, so a single step/direction pin pair controls both motors at once. In other cases you might want to control the motors separately to square the axis during homing.

Squaring uses the motors and homing switches to separately home each motor. To reduce the number of I/O pins needed, there is a special trick. Each axis uses two step pins, but only one home switch pin and one direction pin. Each motor has its own home switch switch, but they are wired to the same I/O pin. The homing sequence drives both motors towards the switches. As soon as one switch is touched, each motor homes separately. As long as the switches are square, the axis should now be square. The $1 setting (step idle delay) should be set to 255 to prevent the motors from turning off, thus preserving the squareness held by the motors. If the motors turn off, residual stress in the mechanical system could cause the axis to "relax" out of square.

See Machines/mpcnc.h as an example of a ganged setup.