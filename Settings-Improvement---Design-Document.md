Status: Strawman - discussion phase

## Problems with Settings

* Changes to the settings structure cause loss of user-configuration / reversion to defaults.
* Numbered settings are hard for users to remember (but on the positive side, are compatible with Grbl Classic).
* The current method for inventing new settings that are not present in Grbl Classic is somewhat ad-hoc - just pick some hitherto-unused numbers.  That doesn't extend well.
* The current settings are sort of grouped in 10s. Limits/Homing are in the $20s, Spindle stuff is in the $30s. This is very limiting and breaks down if the count of a group goes over 10.

## Goals

* Settings should persist across firmware updates.  If new firmware adds additional settings, the old settings should still be honored.
* If you downgrade to old firmware, any new settings that are not understood by the older firmware should be ignored so the old firmware does not break
* It should be possible to revert all settings to the default values and start over
* Setting names should be easy for humans to remember (not arbitrary numbers)
* The setting name scheme should be designed with future evolution in mind
* It should be possible to make a settings-configurable firmware build that can handle a substantial variety of machines.  "One firmware handles every possible machine" is probably too much of a stretch, but it should be possible to cover a pretty big space in one build.  This would avoid the need for everybody to do compiles.
* The complete list of settings should be easy to pass around in text form, to help with support.  Like they way you can currently capture the output of $$, but even easier - and including the info in the startup message, so you don't have to capture that as a separate step.
* Settings should be processor-agnostic as far as possible.
* Settings should accommodate different machine classes - mills, lasers, lathes, plasma cutters, 3d printers, ...

## Implications

* To guard against breakage when upgrading/downgrading, don't change the meaning of an existing setting.  Value sets can be extended in a compatible fashion with care.  Be very careful about changing the basic way of specifying something.  Case in point - g2core changed the set of names for enabling spindles; the new name set was "better", but it caused a lot of sender breakage.  If you need to invent a new scheme, continue to honor the old scheme, and do not reuse any old names in the new scheme with different meanings; create new names.
* It is probably better to store the settings in the main FLASH - perhaps in SPIFFS - rather than on an SD card.
* There should be some way to validate the integrity of the settings store, but it should not be so strict/rigid as to violate the upgrade/downgrade goals.

## Reference
Currently some preferences are stored in the .ini file format. See preferences. Here are some current stats.

* WiFi Settings
  * UsedEntries:223
  * FreeEntries:407
  * All Entries:630
* used = 7136B
* free = 13024B
* 13K available

## Resources

There is an [ESP32 Preferences library](https://github.com/espressif/arduino-esp32/tree/master/libraries/Preferences) that could be suitable for implementing the settings store.  You use it like this:

```
#include <Preferences.h>

Preferences preferences;
preferences.begin("grbl");  // "grbl" is the "namespace"
preferences.getFloat("SpindleMaxSValue", 100.0);  // Second arg is default in case the store doesn't have that key
preferences.getUInt("XAxisStepPin", -1);
```
## Possible Settings (for discussion only now)
* Axes
  * Step pin
  * direction pin
  * limit switch pin
  * CS pin (SPI)
  * Ganged
  * Squared
  * Steps per mm
  * Max Velocity
  * Acceleration
  * Max Travel
  * microsteps
  * Run current
  * hold current
  * stallguard value
* Homing/Limit Switches
* Motion control
  * Enable pin
  * Step Idle Delay
  * RMT
  * Junction Deviation
  * Arc tolerance
  * Enable Trinamic (might be inferred from other settings)
* Reporting
  * Status report options
  * Units
* Spindle
  * Spindle Type uint8_t (None, Relay, PWM, etc)
  * Spindle Max RPM float
  * Spindle RPM Min Float
  * Spindle PWM Off PWM uint16_t
  * Spindle PWM Min uint16_t
  * Spindle PWM Max Uint16_t
  * Spindle I/O output pin
  * Spindle I/O enable pin
  * Spindle I/O direction pin
  * Spindle TX pin
  * Spindle RX pin
  * Spindle TX Enable pin
  * Spindle modbus address uint8_t
  * Spindle Invert Output pin
  * Spindle Invert Enable pin
  * Spindle Invert Direction pin
  * Spindle Enable Piece wise Linear bool (what do we do about the pieces?)
* Custom Stuff
 * Kinematics etc. (might not be practical, because custom compile likely required)

## Implementation

### Command line format

Grbl is already using [ESPxxx] for ESP3D and some other things. It might make sense to use the existing parsing for the '[' and use a... 

**[$SPINDLE_MAX_RPM]200.5**

...format. It it could context switch on the '$' 

### Limit the types involved 

* uint8_t (also used for bool)
* uint16_t
* uint32_t
* int32_t (signed are rare, so all will use this)
* float
* string
* Add more only as needed (maybe byte array)
