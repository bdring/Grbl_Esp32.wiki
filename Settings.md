## Getting Started

Settings are options that affect the behavior of Grbl_Esp32.  They maintain their values when power is off, so when you change a value, the new value persists across reboots and power cycles.  An example setting is "X steps per mm". Commands are actions that happen immediately, without affecting long-term behavior.  An example command is "start a homing cycle".

When you enter a line of text to Grbl_Esp32, if the line does not start with either $ or [, the line is handled by the GCode interpreter.  Otherwise the line is treated as a command or setting.

### Commands and Settings without Values

**$_name_**

If _name_ is a command, that command is executed.  For example, **$H** runs a homing cycle.

If _name_ is a setting, the current value of that setting is displayed.  For example, **$X/Microsteps**  displays `$X/Microsteps=16` - or whatever the current value happens to be.

Case does not matter; you could write **$x/microsteps** instead of **$X/Microsteps** .

_name_ can also be a "classic Grbl" setting number or an ESP3D_WebUI "ESPnnn" name. **$110** displays, for example, `$110=1000.000`, while **$esp105** displays, for example, `$ESP105=GRBL_ESP`

When displaying settings, you can omit part of the name, and every setting whose name contains what you write will be displayed.  For example, **$microsteps** displays

```
$X/Microsteps=16
$Y/Microsteps=16
$Z/Microsteps=16
```

Sometimes you want to display some settings values but the partial name conflicts with a command name.  For example, **$X** is a command, so if you wanted to display every setting that contains "X" in the name, **$X** would execute the command instead of displaying the settings.  You can work around that by preceding the partial name with "*" - so $*x displays all settings whose names contain the letter X.  Alternatively, you could use a longer partial name, like **$x/**

### Commands and Settings with Values

**$_name_=_value_**

If _name_ is a command that accepts an additional parameter, that command is executed with _value_ as the parameter.  For example, **$J=X10.0** performs a jog to X coordinate 10.0

If _name_ is a setting, that setting is changed to that _value_ (after checking that the value is valid).  _name_ can either be a textual name, a classic Grbl setting number, or an ESP32_WebUI "ESPnnn" name.

### Alternate Form

For backwards compatibility, instead of **$_name_** or **$_name_=_value_**, you can write **[_name_]** or **[_name_]_value_** .  Prior to the introduction of the new settings mechanism, **[_name_]** was used only for ESP3D_WebUI settings like **[ESP105]** ; now any setting or command name, whether textual, numerical, or ESPnnn, can be used with either **$_name_** or **[_name_]**.  **$_name_** is preferred; **[_name_]** is provided only for compatibility.

## Commands

|Long Name|Short Name|Old Name|Value|Action|
| -----|----------|-------|------|-----|
|Help|$|$||Show brief help line|
|GrblSettings/List|$$|$$||Show list of GRBL numbered settings and their current values|
|ExtendedSettings/List|$+|$+||Show list of extended numbered settings and their current values.  Extended settings include those in classic GRBL plus numbered settings that were introduced by Grbl_ESP32 prior to the new settings framework|
|Settings/List|$S|||Show list of all settings by textual name and their current values|
|GrblNames/List|$L|||Show the correspondence between numbered settings and textual names|
|ErrorCodes/List|$E||number|Show the error numbers and their descriptions.  If a value is provided, for example $e=5, show the description of only that error number.|
|Jog|$J|$J|jogspec|Perform a jog operation. See [GRBL Commands](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Commands) and [Grbl Jog Specification](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Jogging) |
|GCode/Offsets|$#|$#||Show the GCode parameters such as work offsets. See [GRBL Commands](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Commands)|
|GCode/Modes|$G|$G||Show the GCode parser state. See [GRBL Commands](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Commands)|
|GCode/Check|$C|$C||Toggle GCode checking mode.  See [GRBL Commands](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Commands)| 
|Alarm/Disable|$X|$X||Disable the GRBL Alarm Lock.  See [GRBL Commands](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Commands)|
|Settings/Erase|$NVX|||Erase non-volatile storage, returning all settings to the default values that were established when the firmware was compiled.|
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
|Settings/Restore|$RST||subcommand|Restore saved information.  If subcommand is "$" or "settings", resets the named settings to their default values.  If subscommand is "#" or "gcode", resets the saved GCode offsets to zero.  If subcommand is "@" or "wifi", resets the WiFi/WebUI-related settings to their default values.  If subcommand is "*" or "all", resets everything previously mentioned.|

### Web Commands

TBS

### Settings

TBS

### Authentication

If authentication is enabled at compile time, some of the settings cannot be displayed without at least the "user level" password, and cannot be set without the "admin level" password.  To supply that password, include "pwd=<password>" at the end of the command line.  For example
```
$Sta/SSID=MySSID pwd=admin
```
## Motivation for the New Settings

In classic Grbl, settings had numerical names and values, for example $3=6 mean "invert the directions of the Y and Z axes".  Grbl_Esp32 now has an improved settings mechanism with these advantages:

* Settings have meaningful textual names, for example "Stepper/DirInvert" controls inversion of the motor direction signals.  (This is the same setting as $3 in classic Grbl)
* Setting values that are not fundamentally numerical can be expressed with text.  For example, the value for Stepper/DirInvert can be expressed either as 6 - a bitmask representing Y (2) and Z (4) - or by writing YZ.
* The classic Grbl numbered settings are retained for compatibility with existing GCode senders.  You can use either the old form or the new form to display and modify the numbered settings.
* The storage format for settings is designed to be stable across firmware updates.  Previously, some kinds of firmware changes could invalidate the settings store, requiring you to reestablish your machine configuration.
* The naming scheme for settings is hierarchical so that related settings are easily discerned, and so that it is relatively easy to come up with names for newly invented settings.
* A goal of the new scheme is to allow many aspects of the system to be controlled by settings - aspects that use to require recompilation.  The objective is to provide a single firmware build that can be configured for a wide variety of machines simply by changing settings.
* The ESP3D_WebUI settings, of the form [ESP400], are incorporated into the new scheme.  Those settings now have textual names in addition to the ESPnnn names.  For backwards compatibility, the [...] format for expressing settings is provided in addition to the $...= format.
* There is an extended syntax for displaying and changing settings.  The new syntax has partial matching so you can look at related groups of settings with a single command.
* Classic Grbl has some "commands", for example $H, that have similar syntax as settings, but instead of storing persistent values, they perform some immediate action.  Those commands are integrated into the new scheme and additional ones are provided.
* The code that manages settings and commands was rewritten from the ground up, using object-oriented techniques, so that it is much easier to maintain and to add new settings and commands.

## Syntax Details

* Any line that begins with $ or [ is interpreted as a setting or command.  Lines that do not begin with $ or [ are passed to the GCode interpreter.
* Settings/commands are case-insensitive, except that string values can be case-sensitive for things like passwords.
* If a setting/command line ends with "pwd=xxxxx", that is removed from the line and "xxxxx" is used as the password for authentication purposes.  If the "pwd" is preceded by a space, that space is removed too.
* TBS


