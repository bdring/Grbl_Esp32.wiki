# [FluidNC](https://github.com/bdring/Grbl_Esp32/wiki/FluidNC---About) Compiling

## Use VS Code & PlatformIO 

VS Code is the only method we offer support for. It allows us to control a lot more things than something like the Arduino IDE. We need to control libraries and the versions. Advanced users can use other methods, but please don't expect detailed help with that.

## Compile time options

FluidNC supports both WiFi and Bluetooth connectivity. These libraries have a big impact on firmware size. By default only WiFi is enable. You can use either one, both or none by changing the platformio.ini file.

There is a line near the top **deafault_envs = wifi** Change it per below.

- For Bluetooth only **default_configs = bt**
- For WiFi and Bluetooth **default_configs = wifibt**
- For neither **default_envs = noradio**

