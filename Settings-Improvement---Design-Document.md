Status: Strawman - discussion phase

## Problems with Settings

* Changes to the settings structure cause loss of user-configuration / reversion to defaults.
* Numbered settings are hard for users to remember (but on the positive side, are compatible with Grbl Classic).
* The current method for inventing new settings that are not present in Grbl Classic is somewhat ad-hoc - just pick some hitherto-unused numbers.  That doesn't extend well.

## Goals

* Settings should persist across firmware updates.  If new firmware adds additional settings, the old settings should still be honored.
* If you downgrade to old firmware, any new settings that are not understood by the older firmware should be ignored so the old firmware does not break
* It should be possible to revert all settings to the default values and start over
* Setting names should be easy for humans to remember (not arbitrary numbers)
* The setting name scheme should be designed with future evolution in mind
* It should be possible to make a settings-configurable firmware build that can handle a substantial variety of machines.  "One firmware handles every possible machine" is probably to much of a stretch, but it should be possible to cover a pretty big space in one build.  This would avoid the need for everybody to do compiles.
* The complete list of settings should be easy to pass around in text form, to help with support.  Like they way you can currently capture the output of $$, but even easier - and including the info in the startup message, so you don't have to capture that as a separate step.

