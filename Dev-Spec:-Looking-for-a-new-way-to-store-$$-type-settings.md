## Looking for a new way to store $$ type settings

### The Problem

The settings are all stored in a single struct (settings_t in settings.h). This struct is saved to flash with a checksum. When the settings are read, the checksum is calculated. If it fails to match, the defaults will be loaded. If the struct definition is changed due to adding new settings, the checksum will fail to match. If any values have changed from the default, the changes will be lost.

There is also a version number stored. This is read before testing the checksum. If the version does not match, the checksum is ignored and the defaults are loaded.

Loosing changed settings is a pain. Most users will not know the version has changed and fail to backup their values. This discourages developers from adding new settings

### The Goal

The goal is to be able to add new settings without loosing the changes made by the user. The bigger goal is to reduce the need to recompile when things are changed. This may require frequent changes to the number of settings.

### General Requirements

- This cannot break the compatibility of existing senders on the basic AVR Grbl compatible settings.

### Nice to Have Features

- Read and write settings from SD card

### Reference

Currently some preferences are stored in the .ini file format. See [preference.h](https://github.com/espressif/arduino-esp32/blob/master/libraries/Preferences/src/Preferences.h). Here are some current stats. 

- WiFi Settings 
  - UsedEntries:223
  - FreeEntries:407 
  - AllEntries:630
- used = 7136B
- free = 13024B
- 13K available
