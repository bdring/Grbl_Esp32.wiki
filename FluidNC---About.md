# FluidNC (Next Generation Grbl_ESP32)

## Introduction

**FluidNC** is the next generation of Grbl_ESP32. It has a lot of improvements over Grbl_ESP32. Partial list of improvements is show below.

It is not ready to control complete machines yet. There are many features that don't fully work yet. With that said, if you want to get a feel for it without a full set of documentation and limited support, try loading the YamlSettings branch. We welcome any feedback you have.

## Firmware Architecture

- Object Oriented
- Hierarchical Design
- Hardware abstraction at the higher levels
- Extensible - Adding new feature is much easier for the firmware as well as gcode senders.

## Machine Definition Method

Grbl_ESP32 used machine definition files (myMachineDef.h) and config.h to define a machine. Any change required a recompile. The goal with Fluid is that virtually everyone uses the same compiled firmware and configures it with a file that is dynamically loaded. This file can be uploaded via the serial port of via Wifi.

Fluid uses a yaml file to store this definition. This file is stored in the Flash file system of the ESP32. It can be uploaded at boot 

## Basic Grbl Compatibility

The intent is to maintain as much Grbl compatibility as possible. This will be 100% compible with general operation, but the $ settings will not persist in the normal form. Some $settings like the $10 status reporting format will likely persist as many senders set that on startup.    


## I/O Pins

The definition of pins is very powerful an does not relay on complicated masks with other pins. The capability of pins are known by the firmware, so warning will be issued if you try to assign feature input or output only pins incorrectly. It will catch mistakes, like assigning the same pin to more than one feature. Inverting pins or assigning pulls, etc is done at the pin level. The input or output requirement is determined by the feature you are assigning it to.

- **feed_hold: gpio.12:low:pu**  This creates an input pin, sets up active low logic and adds a pull up resistor.
- **mist: gpio.21:low** This creates an output pin. The active state of the pin is low. This mean when mist is turned on the pin will be low. 

## Spindles

You can configure as many spindle types as you need per machine. Lasers are considered spindles in Fluid. You give a tool number range for each spindle. You change spindles with the M6 Tn, where n is the tool number, to change spindles. This could allow you to have a machine with a router spindle and a laser on the same machine. A single gcode file could allow you to etch and cutout a part. Most CAM programs support tool numbers. 

## Homing

Homing parameters are setup per axis. Each axis can have its own homing speeds and switch pull offs.



