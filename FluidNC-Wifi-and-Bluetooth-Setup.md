# [FluidNC](https://github.com/bdring/Grbl_Esp32/wiki/FluidNC---About) Wifi and Bluetooth Setup

### Status 

This document is incomplete and evolving daily.

### Wifi and/or Bluetooth

The availability of WiFi and/or Bluetooth is a compile time option. The default is WiFi only. [See this page](https://github.com/bdring/Grbl_Esp32/wiki/FluidNC-Compiling) for more details.

### comms:

```yaml
comms:
  telnet_enable: true
  telnet_port: 23
  http_enable: true
  http_port: 80
  hostname: fluidnc
  wifi_ap:
    ssid: FluidNC
    ip_address: 10.0.0.1
    gateway: 10.0.0.1
    netmask: 255.255.0.0
    dhcp: true
    channel: 1

  wifi_sta:
    ssid: FluidNC
    ip_address: 10.0.0.1
    gateway: 10.0.0.1
    netmask: 255.255.0.0
    dhcp: true

```

### paswords

The passwords are stored in flash memory and not in a config file. There are no commands to tell you the current password. This offers a little bit of security. Someone with direct access to the ESP32 can dump the flash and find the password. For better security you should use a network firewall. 

- **Station (your home wifi) Password** $Sta/Password=<password>

