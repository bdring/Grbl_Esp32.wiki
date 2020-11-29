## Macro Button Feature

### Overview

Macro buttons allow you to associate a switch closure with a simple command like homing or running a file from the SD card.

### Electrical

Buttons are typically used as normally open GPIO inputs that switch to ground. They need a pull up resistor to hold the pin in a high state when not closed to ground. Most pins have an internal pull up that will be used. GPIO pins 34 through 39 do not have a pull up resistor and you will need to add them. A 10k pull up to 3.3v is typical.

**Advanced:** You can use normally closed switches. You will have to invert the logic using the **#define INVERT_CONTROL_PIN_MASK** in config.h

### Implementation

Macro buttons are similar to the control switches (reset, hold, etc). You can define up to (4) of them. You add them to your machine definition file like...

```#define MACRO_BUTTON_0_PIN		GPIO_NUM_13```

If it detects a macro button push, it will call a function like this.

```user_defined_macro(CONTROL_PIN_INDEX_MACRO_0);  ```

This function must be created by the user and added to the firmware. This is typically done an a new file.

The easier way to execute macro functions is via the Serial2Socket.push(...) function, like this for homing.

```inputBuffer.push("$H\r");``` 

### Example

The Polar Coast adds (3) macro buttons. You can look at that machine definition file. polar_coaster.cpp has the user_defined_macro function.  It has a home button , a button to run gcode file 1.nc and a button to run 2.nc for the SD card. This is a simple way to make a headless machine.

***
### Doc for new version coming soon
***
## Macro Button Feature

### Overview

Macro buttons allow you to associate a switch closure with a macro. A basic macro can be simple commands or run a file from an SD card or the ESP32 flash file system. Advanced macros are written into the firmware and can do complex calculations and branch on conditions.

### Electrical

Button are connected to GPIO. They can be normally open or normally closed. They are part of control button group and can be inverted with `#define INVERT_CONTROL_PIN_MASK Bnnnnnnnn`  in the config.h file. You can see them in the response to the ? command when they are in the active state.  

### Machine Definition

Macro buttons are similar to the control switches (reset, hold, etc). You can define up to (4) of them. You add them to your machine definition file like...

```#define MACRO_BUTTON_0_PIN		GPIO_NUM_13```

### Settings

Basic macros are implemented using settings. **$User/Macro0=** assigns a macro to button 0.

- **Single Command**: This can be any command or gcode. Example:**$User/Macro0=$H**
- **Multiple commands**: Place and ampersand "&" between commands (limit 250 chars). Example: **$User/Macro0=G90&G53G0Z-1&G0X0Y0**
- **File from SD Card: Example**: Use the $SD/Run command and a filename Example: **$User/Macro0=$SD/Run=/foo.nc**
- **File from ESP32 Flash File System**:  Use the $LocalFS/Run command and a filename. Example: **$User/Macro0=$LocalFS/Run=/bar.nc**

**Note:** Do a **$SD/List** or **$LocalFS/List** command to see the exact format of the filename to use (slashes, etc) when specifying files.  

A file can be gcode, most Grbl_ESP32 commands and settings or a mixture of both. 

You must be in the idle state to execute button macros.

### Advanced Macros

When a macro button is pushed Grbl_ESP32 calls the  **user_defined_macro(uint8_t index)** function with the button number (0-3) as the parameter. This is a weakly defined function. This means, if you provide your own version, the compiler will use that instead. Put this in a file in the Custom folder. Provide a reference to it in your machine definition file with....

`#define CUSTOM_CODE_FILENAME "Custom/my_file.cpp"`


