## Getting Started

Settings are options that affect the behavior of Grbl_Esp32.  They maintain their values when power is off, so when you change a value, the new value persists across reboots and power cycles.  An example setting is "X/StepsPerMm". Commands are actions that happen immediately, without affecting long-term behavior.  An example command is "start a homing cycle".  You can get a list of settings by typing **$settings/list** - or just **$s** - in a Grbl serial console.  You can get a list of commands with either **$commands/list** or **$cmd** .  The list that is displayed depends on the build options that were used when Grbl_Esp32 was compiled.  For example, the number of axes that are configured in the build affects the presence of certain axis settings.

When you enter a line of text to Grbl_Esp32, if the line does not start with either $ or [, the line is handled by the GCode interpreter.  Otherwise the line is treated as a command or setting.

### Commands and Settings without Values

**$_name_**

If _name_ is a command, that command is executed.  For example, **$H** runs a homing cycle.

If _name_ is a setting, the current value of that setting is displayed.  For example, **$X/Microsteps**  displays `$X/Microsteps=16` - or whatever the current value happens to be.

Case does not matter; you could write **$x/microsteps** instead of **$X/Microsteps** .

_name_ can also be a "classic Grbl" setting number or an ESP3D_WebUI "ESPnnn" name. For example, **$110** displays something like `$110=1000.000`, while **$esp105** displays something like `$ESP105=GRBL_ESP`

When displaying settings, you can supply a partial name and every setting whose name contains that substring will be displayed.  For example, **$micros** displays

```
$X/Microsteps=16
$Y/Microsteps=16
$Z/Microsteps=16
```

Sometimes you want to use a partial name that conflicts with a command name.  For example, **$X** is a command, so if you wanted to display every setting that contains "X", **$X** would execute the command instead of displaying the settings.  You can work around that by preceding the partial name with "*" - so $*x displays all settings whose names contain the letter X.  Alternatively, you could use a longer partial name, like **$x/**

### Commands and Settings with Values

**$_name_=_value_**

If _name_ is a command that accepts an additional parameter, that command is executed with _value_ as the parameter.  For example, **$J=X10.0** performs a jog to X coordinate 10.0

If _name_ is a setting, the setting is changed to that _value_ (after checking that the value is valid).  _name_ can either be a textual name, a classic Grbl setting number, or an ESP32_WebUI "ESPnnn" name.

Partial names do not work when a value is present.

### Alternate Form

For backwards compatibility, instead of **$_name_** or **$_name_=_value_**, you can write **[_name_]** or **[_name_]_value_** .  Prior to the introduction of the new settings mechanism, **[_name_]** was used only for ESP3D_WebUI settings like **[ESP105]** ; now any setting or command name, whether textual, numerical, or ESPnnn, can be used with either **$_name_** or **[_name_]**.  **$_name_** is preferred; **[_name_]** is provided only for compatibility.

## Grbl Commands

If there is an entry in the "Grbl Name" column, the command exists in "classic Grbl"; otherwise the command is specific to Grbl_Esp32.

|Long Name|Short Name|Grbl Name|Value|Action|
| -----|----------|-------|------|-----|
|Help|$|$||Show brief help line|
|GrblSettings/List|$$|$$||Show list of GRBL numbered settings and their current values|
|ExtendedSettings/List|$+|||Show list of extended numbered settings and their current values.  Extended settings include those in classic GRBL plus numbered settings that were introduced by Grbl_ESP32 prior to the new settings framework|
|Settings/List|$S|||Show list of all settings by textual name and their current values|
|GrblNames/List|$L|||Show the correspondence between numbered settings and textual names|
|ErrorCodes/List|$E||number|Show the error numbers and their descriptions.  If a value is provided, for example $e=5, show the description of only that error number.|
|Jog|$J|$J|jogspec|Perform a jog operation. See [GRBL Commands](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Commands) and [Grbl Jog Specification](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Jogging) |
|GCode/Offsets|$#|$#||Show the GCode parameters such as work offsets. See [GRBL Commands](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Commands)|
|GCode/Modes|$G|$G||Show the GCode parser state. See [GRBL Commands](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Commands)|
|GCode/Check|$C|$C||Toggle GCode checking mode.  See [GRBL Commands](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Commands)| 
|Alarm/Disable|$X|$X||Disable the GRBL Alarm Lock.  See [GRBL Commands](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Commands)|
|Settings/Stats|$V|$V||Show non-volatile storage statistics - Used entries, free entries, and total entries|
|Home|$H|$H||Home all axes See [GRBL Commands](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Commands)|
|Home/X|$HX|||Home the X axis|
|Home/Y|$HY|||Home the Y axis|
|Home/Z|$HZ|||Home the Z axis|
|Home/A|$HA|||Home the A axis|
|Home/B|$HB|||Home the B axis|
|Home/C|$HC|||Home the C axis|
|System/Sleep|$SLP|$SLP||Enter sleep mode. See [GRBL Commands](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Commands)|
|Build/Info|$I|||Display build information|
|GCode/StartupLines|$N|||Display all GCode startup lines. See [GRBL Commands](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Commands)|
|Settings/Erase|$NVX|||Erase non-volatile storage, returning all settings to the default values that were established when the firmware was compiled.  If authentication is enabled, this requires admin privileges.|
|Settings/Restore|$RST||subcommand|Restore saved information.  If subcommand is "$" or "settings", resets the named settings to their default values.  If subscommand is "#" or "gcode", resets the saved GCode offsets to zero.  If subcommand is "@" or "wifi", resets the WiFi/WebUI-related settings to their default values.  If subcommand is "*" or "all", resets everything previously mentioned.  If authentication is enabled, this requires admin privileges.|

### Extended Commands

Extended commands control or display various aspects of the system.  The distinction between Grbl Commands and Extended Commands is, to some extent, an historical artifact reflecting limitations of Grbl running on AVR microprocessors.  The distinction might be eliminated in the future. Many of the extended commands were first introduced with the WebUI interface, but they are not entirely WebUI-specific.  For example, the commands for managing files are useful from the command line.

Commands that say "_For program use._" are primarily intended for use by the WebUI internal code, as their input and output formats are optimized for communicating with computer code instead of humans.  They can be issued directly by humans, but there are more human-friendly ways of doing the same thing.

The "LocalFS" commands refer to a file system that is implemented in storage that is on the microprocessor module, not on an external SD card.  That local file system is sometimes called "SPIFFS", referring to a particular format that is often used to manage on-module storage.

|Full Name|Old Name|Auth|Value|Description|
|-|-|-|-|-|
|WebUI/Help|ESP|||Show a WebUI help message|
|WebUI/Help|ESP0|||Show a WebUI help message|
|WebUI/List|ESP400|User||List all of the ESPxxx commands.  _For program use._|
|WebUI/Set|ESP401|Admin|params|Set a setting according to the value string P=fullname T=type V=value .   _For program use._|
|WebUI/SetUserPassword|ESP555|Admin|password|Set the administrator password.  If the value is not given, restore the default password.|
|System/Stats|ESP420|User||Show an extensive list of system information|
|System/Control|ESP444|Admin|RESTART|Restart the Grbl controller.  Requires value = RESTART|
|Firmware/Info|ESP800|||Show firmware information|
|Sta/Setup|ESP103|Admin|params|Setup the WiFi station parameters on one line. The value is a string like IP=ipaddress MSK=netmask GW=gateway . You can also set these with individual settings.  _For program use._|
|System/IP|ESP111|||Show the system's IP address|
|WiFi/ListAPs|ESP410|User||List the WiFi access points that are reachable.|
|Radio/State|ESP115|Admin|state|Set the radio state.  Value is STA for WiFi station mode, AP for WiFi Access Point mode, BT for Bluetooth, or OFF|
|SD/Status|ESP200|User||Show the SD card insertion status.| 
|SD/List|ESP210|User||List files on the SD card.|
|SD/Delete|ESP215|User|path|Delete a file or directory from the SD card.  Value is the file or directory pathname.|
|SD/Run|ESP220|User|path|Run a GCode program from the SD card.  Value is the file pathname.|
|Notification/Send|ESP600|User|message|Send the value "message" as a notification.|
|Notification/Setup|ESP610|Admin|params|Setup notifications.  The value is a string like TYPE=NONE|PUSHOVER|EMAIL|LINE T1=token1 T2=token2 TS=settings , which sets all the notification parameters in one line.  You can also set individual notification parameters with settings.  _For program use._|
|LocalFS/List||User|path|List files in local filesystem.  If a value is supplied, lists only that subdirectory.|
|LocalFS/Run|ESP700|User|path|Run a GCode program from the local filesystem.  Value is the file pathname.|
|LocalFS/Format|ESP710|Admin|FORMAT|Reformat the local filesystem.  Requires value = FORMAT|
|LocalFS/Size|ESP720|User||Show used space and free space in local filesystem|
|LocalFS/ListJSON||User|path|List files in local filesystem in JSON format.  If a value is supplied, lists only that subdirectory.  JSON format is designed so a computer program can easily interpret the data.   _For program use._|

### Grbl Settings

Many of the numbered settings below are present in classic Grbl and their meanings are as defined [Grbl Configuration](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Configuration). The new ones are the Spindle/ settings (33-36), the A, B, and C axis settings (1x3, 1x4, 1x5), and the additional settings for driver modules (1x3, 1x4, 1x5, and 1x6).  The meaning of new settings can usually be inferred from the name, type, and units.

The allowable values for a setting depends on its Type.  For Int and Float settings, Min and Max are the minimum and maximum values.  For String settings, Min and Max constrain the length of the string.

Flag settings can be either ON (alternatively 1) or OFF (alternatively 1).

AxisMask settings can be expressed either as a numerical sum of bits, where 1 represents the X axis, 2 is Y, 4 is Z, 8 is A, 16 is B, and 32 is C, or as a list of axis letters.  For example axes X and Z can be expressed either as the number 5 (1 + 4) or as the string **XZ**. The numerical form is provided for backwards compatibility, while the letter form is easier to remember and type.  If you want to clear an axis mask, you can do it either by writing $**_name_=0** or simply **$_name_=**  (with nothing after the equals sign).

Enum settings have a specified set of allowable values, that can be expressed either as a small integer or a name.

|Full Name|GRBL #|Type|Units|Default|Min|Max|
|-|-|-|-|-|-|-|
|Stepper/Pulse|0|Int|usec|3|3|1000|
|Stepper/IdleTime|1|Int|msec|250|0|255|
|Stepper/StepInvert|2|AxisMask||0|||
|Stepper/DirInvert|3|AxisMask||0|||
|Stepper/EnableInvert|4|Flag||OFF|||
|Limits/Invert|5|Flag||ON|||
|Probe/Invert|6|Flag||OFF|||
|Report/Status|10|Int||1|0|2|
|GCode/JunctionDeviation|11|Float||0.01|0|10|
|GCode/ArcTolerance|12|Float||0.002|0|1|
|Report/Inches|13|Flag||OFF|||
|Limits/Soft|20|Flag||OFF|||
|Limits/Hard|21|Flag||OFF|||
|Homing/Enable|22|Flag||OFF|||
|Homing/DirInvert|23|AxisMask||3 (XY)|
|Homing/Feed|24|Float|mm/min|200|0|10000|
|Homing/Seek|25|Float|mm/min|2000|0|10000|
|Homing/Debounce|26|Float||250|0|10000|
|Homing/Pulloff|27|Float||1|0|1000|
|GCode/MaxS|30|Float|arbitrary|1000|0|100000|
|GCode/MinS|31|Float|arbitrary|0|0|100000|
|GCode/LaserMode|32|Flag||OFF|
|GCode/Line1|N1|String|||0|255|
|GCode/Line0|N0|String|||0|255|
|Spindle/PWM/Frequency|33|Float|cycles/sec|5000|0|100000|
|Spindle/PWM/Off|34|Float|percent|0|0|100|
|Spindle/PWM/Min|35|Float|percent|0|0|100|
|Spindle/PWM/Max|36|Float|percent|100|0|100|
|Report/StallGuard||AxisMask||0|||
|Spindle/Type||Enum||NONE||NONE or PWM or RELAY or LASER or DAC or HUANYANG or BESC|
|X/StepsPerMm|100|Float|steps/mm|100|1|100000|
|X/MaxRate|110|Float|mm/min|1000|1|100000|
|X/Acceleration|120|Float|mm/sec^2|200|1|100000|
|X/MaxTravel|130|Float|mm|300|1|100000|
|X/Current/Run|140|Float|amperes|0.25|0|20|
|X/Current/Hold|150|Float|amperes|0.125|0.05|20|
|X/Microsteps|160|Int|microsteps/step|16|0|256|
|X/StallGuard|170|Int|register value|16|-64|63|
|Y/StepsPerMm|101|Float|steps/mm|100|1|100000|
|Y/MaxRate|111|Float|mm/min|1000|1|100000|
|Y/Acceleration|121|Float|mm/sec^2|200|1|100000|
|Y/MaxTravel|131|Float|mm|300|1|100000|
|Y/Current/Run|141|Float|amperes|0.25|0|20|
|Y/Current/Hold|151|Float|amperes|0.125|0.05|20|
|Y/Microsteps|161|Int|microsteps/step|16|0|256|
|Y/StallGuard|171|Int|register value|16|-64|63|
|Z/StepsPerMm|102|Float|steps/mm|100|1|100000|
|Z/MaxRate|112|Float|mm/min|1000|1|100000|
|Z/Acceleration|122|Float|mm/sec^2|200|1|100000|
|Z/MaxTravel|132|Float|mm|300|1|100000|
|Z/Current/Run|142|Float|amperes|0.25|0|20|
|Z/Current/Hold|152|Float|amperes|0.125|0.05|20|
|Z/Microsteps|162|Int|microsteps/step|16|0|256|
|Z/StallGuard|172|Int|register value|16|-64|63|
|A/StepsPerMm|103|Float|steps/mm|100|1|100000|
|A/MaxRate|113|Float|mm/min|1000|1|100000|
|A/Acceleration|123|Float|mm/sec^2|200|1|100000|
|A/MaxTravel|133|Float|mm|300|1|100000|
|A/Current/Run|143|Float|amperes|0.25|0|20|
|A/Current/Hold|153|Float|amperes|0.125|0.05|20|
|A/Microsteps|163|Int|microsteps/step|16|0|256|
|A/StallGuard|173|Int|register value|16|-64|63|
|B/StepsPerMm|104|Float|steps/mm|100|1|100000|
|B/MaxRate|114|Float|mm/min|1000|1|100000|
|B/Acceleration|124|Float|mm/sec^2|200|1|100000|
|B/MaxTravel|134|Float|mm|300|1|100000|
|B/Current/Run|144|Float|amperes|0.25|0|20|
|B/Current/Hold|154|Float|amperes|0.125|0.05|20|
|B/Microsteps|164|Int|microsteps/step|16|0|256|
|B/StallGuard|174|Int|register value|16|-64|63|
|C/StepsPerMm|105|Float|steps/mm|100|1|100000|
|C/MaxRate|115|Float|mm/min|1000|1|100000|
|C/Acceleration|125|Float|mm/sec^2|200|1|100000|
|C/MaxTravel|135|Float|mm|300|1|100000|
|C/Current/Run|145|Float|amperes|0.25|0|20|
|C/Current/Hold|155|Float|amperes|0.125|0.05|20|
|C/Microsteps|165|Int|microsteps/step|16|0|256|
|C/StallGuard|175|Int|register value|16|-64|63|

### WebUI Settings

WebUI settings configure the way that Grbl_Esp32 connects to the network - either by connecting to an external WiFi router (STA - Station - mode), by acting as an access point to which other machines can connect (AP), or by Bluetooth (BT).  AP mode is primarily used for initial setup, so you can talk to Grbl_Esp32 for the purpose of setting up the Station parameters.  AP mode could also be used for very limited networking situations, for example a workshop without WiFi, connecting a single computer to Grbl_ESP32.  The ESP32's AP software can handle only a few client connections, so it is not suitable for use as a general-purpose wireless router.

Some of the settings below are only available if a corresponding configuration option is enabled when the firmware is compiled.

The default values shown below can be changed by modifying the source and recompiling; the defaults as shown are the ones for unmodified source.

Some of the settings groups below can be set _en masse_ on a single line with a WebUI Command in the table above - or you can set them individually.

|Full Name|Old Name|Default|Values|Description|
|-|-|-|-|-|
|WebUI/UserPassword||user|string|User password|
|WebUI/AdminPassword||admin|string|Admin password|
|Radio/Mode|ESP110|AP|NONE or STA or AP or BT|Radio mode|
|System/Hostname|ESP112|grblesp|string|Hostname seen by other machines on the network|
|Sta/SSID|ESP100||string|Station SSID|
|Sta/Password|ESP101||string|Station Password|
|Sta/IPMode|ESP102|DHCP|DHCP or Static|Station IP Mode|
|Sta/IP||0.0.0.0|IP address|Station Static IP|
|Sta/Gateway||0.0.0.0|IP address|Station Static Gateway|
|Sta/Netmask||0.0.0.0|IP mask|Station Static Netask|
|AP/SSID|ESP105|GRBL_ESP|string|AP SSID|
|AP/Password|ESP106|12345678|string|AP Password|
|AP/IP|ESP107|192.168.0.1|IP address|AP Static IP address|
|AP/Channel|ESP108|1|number|AP Channel number|
|Http/Enable|ESP120|ON|ON or OFF|HTTP Enable|
|Http/Port|ESP121|80|number|HTTP Port number|
|Telnet/Enable|ESP130|ON|ON or OFF|Telnet Enable|
|Telnet/Port|ESP131|23|number|Telnet Port|
|Bluetooth/Name|ESP140|btgrblesp||Bluetooth name|
|Notification/Type||NONE|NONE or LINE or PUSHOVER or EMAIL|Notification type|
|Notification/T1|||string|Notification Token 1|
|Notification/T2|||string|Notification Token 2|
|Notification/TS|||string|Notification Settings|

### Authentication

If authentication is enabled, some of the settings cannot be displayed without at least the "user level" password, and cannot be set without the "admin level" password.  When commands and settings are managed via WebUI, a login procedure sets the password so it need only be supplied once.  If authentication is on and you need to execute a protected command from a serial monitor, include "pwd=<password>" at the end of the command line - separated from the value with a space, if necessary.  For example
```
$Sta/SSID=MySSID pwd=admin
```

At present, to enable authentication you must uncomment `#define ENABLE_AUTHENTICATION `in config.h and recompile.

## Motivation for the New Settings Mechanism

In classic Grbl, settings had numerical names and values, for example $3=6 mean "invert the directions of the Y and Z axes".  Grbl_Esp32 now has an improved settings mechanism with these advantages:

* Settings have meaningful textual names, for example "Stepper/DirInvert" controls inversion of the motor direction signals.  (This is the same setting as $3 in classic Grbl)
* Setting values that are not fundamentally numerical can be expressed with text.  For example, the value for Stepper/DirInvert can be expressed either as 6 - a bitmask representing Y (2) and Z (4) - or by writing YZ.
* The classic Grbl numbered settings are retained for compatibility with existing GCode senders.  You can use either the old form or the new form to display and modify the numbered settings.
* The storage format for settings is designed to be stable across firmware updates.  Previously, some kinds of firmware changes could invalidate the settings store, requiring you to reestablish your machine configuration.
* The naming scheme for settings is hierarchical so that related settings are easily discerned, and so that it is relatively easy to come up with names for newly invented settings.
* The ESP3D_WebUI settings, of the form [ESP400], are incorporated into the new scheme.  Those settings now have textual names in addition to the ESPnnn names.  For backwards compatibility, the [...] format for expressing settings is provided in addition to the $...= format.
* There is an extended syntax for displaying and changing settings.  The new syntax has partial matching so you can look at related groups of settings with a single command.
* Classic Grbl has some "commands", for example $H, that have similar syntax as settings, but instead of storing persistent values, they perform some immediate action.  Those commands are integrated into the new scheme and additional ones are provided.
* A goal of the new scheme is to allow many aspects of the system to be controlled by settings - aspects that use to require recompilation.  The objective is to provide a single firmware build that can be configured for a wide variety of machines simply by changing settings.  To support that goal, the code that manages settings and commands was rewritten from the ground up, using object-oriented techniques, so that it is much easier to maintain and to add new settings and commands.
* Newly-invented settings will have only textual names; they will not be assigned setting numbers or ESPnnn names.  Numeric names have little mnemonic value, while managing a numeric namespace becomes very difficult over time. 
