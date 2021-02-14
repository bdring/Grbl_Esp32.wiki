# Intro

This page basically describes a walk through to compile Grbl_Esp32 with VSCode/PlatformIO.

Your starting point
* Mandatory
    * Experience in C programming, e.g. in Arduino IDE
    * Basic CNC know how
    * ESP32 DevKit board
    * USB cable

* Optional
    * A complete hardware like [Bart´s Tindie board](https://www.tindie.com/products/33366583/grbl_esp32-cnc-development-board-v41/)
    * Preferrable the CNC machine (incl. motor driver, steppers, buttons, etc.) should be basically up and running

Having said this, let´s concentrate on making this project work in order to be prepared to transfer Grbl style G code into movements for your machine.

# PlatformIO vs. Arduino ID

**Arduino IDE** is a quite simple entry point for microcontroller development, like the whole Arduino hardware.
It´s stable, well documented and the first "Hello world!" event hopefully takes a small portion of time. Board, USB cable and an example sketch are enough. The sketches are locally stored in your filesystem, new feature means new compilation, upload and there you go.

A project like Grbl_Esp32 has some more requirements like
* version control
* multiple programmers working in parallel
* code review
* different stages (called branches) from development -> testing -> stable releases
* documentation needs like this wiki, issue tracking, etc.

Core programmers decided to make use of a professional environment to reflect these needs
1. [Visual Studio Code](https://code.visualstudio.com/), an open source environment with focus on code editing and version control. Available for Windows, macOS and Linux. Be aware of potential misunderstanding. **Visual Studio Code** (open source and used here) is not Visual Studio, both are Microsofts products. We´ll call it **VSCode** from here on.
2. [PlatformIO](https://platformio.org/). It "knows" the ESP32 and can build, compile and upload new programs encapsuled in a comfortable context. To be specific, PlatformIO is an [extension](https://code.visualstudio.com/docs/editor/extension-gallery) to VS Code.

  We´ll get to known other extensions to make programming comfortable. PlatformIO is a system for compiling code for many different kinds of microcontrollers, including ESP32.  It automates the processes of setting up compiler toolchains, development frameworks, and library packages. Arduino IDE also does those things, but PlatformIO works faster - a lot faster in many cases - and can handle many advanced coding situations where Arduino IDE struggles.  PlatformIO does not have a built-in code editor, so PlatformIO is not an "IDE" (Intgrated Development Environment).  You cannot directly edit code with PlatformIO itself, like you can with Arduino IDE.  But that is not a problem because PlatformIO works together well with many other code editors; the combination of another editor and PlatformIO forms the IDE.

  VSCode is a full-featured code editing and maintenance system that is very popular.  VSCode has many extensions to give it extra capabilities.  One such extension makes it very easy to use PlatformIO within VSCode.  If you are an experienced programmer who is familiar with a different editor like Atom, Visual Studio, vi, or EMACS, you can probably find instructions for using PlatformIO with that editor.  Otherwise, we recommend that you use VSCode according to the instructions here.

Let´s take a walk through a fresh installation and finally upload Grbl_Esp32 onto the ESP32 for first testing.

# Installation of VSCode & PlatformIO
## 1. Git
The VSCode version control system is based on [Git](https://en.wikipedia.org/wiki/Git). There are several Git clients available in the market, just make sure you take one being suitable for your operating system and it should offer the regular git executable. This allows operations like cloning, merging, syncing to/from GitHub repositories. The author uses [git-scm](http://www.git-scm.com), also available for Windows, macOS and Linux. Just accept all standard preferences during installation. Now you have git functionality on your operating system level.

## 2. VSCode
Install [Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=platformio.platformio-ide) by following the [documentation](https://docs.platformio.org/en/latest/integration/ide/vscode.html). A fresh installation of VSCode, here in Windows, looks like this.</p>
<img src="https://github.com/JensHauser/Grbl_Esp32_JH/wiki/images/VSCode.png" width="75%">

## 3. PlatformIO extension
Go to the VSCode extensions tab (the one at the bottom left corner) to search for the **extension PlatformIO** and install it.
<img src="https://github.com/JensHauser/Grbl_Esp32_JH/wiki/images/PlatformIO.png" width="75%">

## 4. GitLens extension (optional)
**Extension GitLens** offers code comparison and the whole functionality of git for VSCode. Search for the extension "GitLens" and install it. See picture below.

## 5. C/C++ extension
Most of the Grbl_Esp32 source code is written in C/C++, so some assistance in highlighting keywords, code folding, etc. make sense to ease life.
It´s a matter of personal preference, which one you take. The author uses VSCode **extension C/C++** from Microsoft. See picture below.

## 6. Final overview of installed extensions

<img src="https://github.com/JensHauser/Grbl_Esp32_JH/wiki/images/OtherExtensions.png" width="75%">

If you made it up here, the installation is finished and we´ll start over with project setup.

## Hints
* no Git VSCode extension, no repository usage!

# Setting up the project
PlatformIO is thinking in projects. A project has a name, a location on your file system, a framework and a target board.
In this example, the following parameters apply:

* name "Grbl_Esp32_JH"

* Board "Espressif ESP32 Dev Module". 
  Watch for potentially different boards, see [wiki](https://github.com/bdring/Grbl_Esp32/wiki/ESP32-DevKit-Versions).
  The author makes use of a chip "Espressif ESP32-WROOM-32U" on "ESP32-DevKitC 4" [board](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/hw-reference/esp32/get-started-devkitc.html).

* Framework "Arduino". Luckily, this is integrated into PlatformIO. You could also install the Espressif framework, which is -for this example- too much effort and overhead with no benefit for basic introduction.
<img src="https://github.com/JensHauser/Grbl_Esp32_JH/wiki/images/PlatformIO-ProjectWizard.png" width="75%">

# Customize "src/machines/test_drive.h"
Each CNC machine requires some specific machine setup. Grbl_ESP32 compiles with "test_drive.h" as the machine definition. You eventually need to set the machine definition file in folder "machine.h".

The default setup is a test drive mode, selected by the line #include "src/Machines/test_drive.h" in **Machine.h**. It creates a virtual 3-axis machine that you can safely play with on an ESP32 dev module by itself or attached to any hardware. It does not actually change the state of any pins, so it is safe to use without worrying about floating input pins or shorted output pins.

To use with actual hardware, you must use one of the existing machine definition file in the Machines/ subdirectory, or create your own. For example the Grbl_ESP32 Development Board uses the file Machines/3axis_v4.h. If your hardware does not match one of the predefined machines, you can make your own file, perhaps using one of the predefined ones as a starting point. See this [wiki page](https://github.com/bdring/Grbl_Esp32/wiki/Setting-Up-the-I-O-Pins). In Machine.h, #include your file instead of Machines/test_drive.h.

# How to compile Grbl_Esp32 (USB, over the air, Web UI)
Open VScode and move to the **source control** tab. We´re now cloning the **main** git branch of repository https://github.com/bdring/Grbl_Esp32. Say, we´ll download all the source codes into a new folder on our machine. That takes a minute and you´ll be asked where to store the files.
<img src="https://github.com/JensHauser/Grbl_Esp32_JH/wiki/images/CloneRepo.png" width="75%">

Done.

The regular procedure when working with Git repositories is
* clean

  The "Clean" step is automatic (for most people) and compiles much faster if you only use it when you have to. The author made mixed experiences from time to time, a fresh clean could be solving issues. Let´s take it into consideration for a proper walk through here.
* build
* upload
* monitor

Click on **PlatformIO::clean** icon in the blue ribbon (the trash bin symbol).

Now start your first **build** process. All standard(!) parameters, which might/might not fit to your board, will be compiled into a file.
Just click on the **PlatformUI:Build** button (The white hook in the blue ribbon below, mouse-over to verify).
<img src="https://github.com/JensHauser/Grbl_Esp32_JH/wiki/images/PlatformIO-Build.png" width="75%">

## Upload via USB
Now connect your ESP32 board via USB to your PC.
Remember, this basic procedure is related to the chip, not the board. In other words, you could take 
* Espressif DevKit board
* Bart´s Grbl_ESP32 CNC Development Board V4.1
<img src="https://cdn.tindiemedia.com/images/resize/9qjItWZzKMC55M--S2gzUgs3BY0=/p/full-fit-in/1200x800/i/05128/products/2018-10-07T20%3A50%3A44.596Z-20181007_153758.jpg?1606306133" width="75%">

* Your own board
<img src="https://github.com/JensHauser/Grbl_Esp32_JH/wiki/images/ESP32BoardJens.jpg" width="75%">

### Hints
* some ESP32 boards require to press the EN button to initiate programming. This could be compensated by adding a [capacitor](https://randomnerdtutorials.com/solved-failed-to-connect-to-esp32-timed-out-waiting-for-packet-header/)
* PlatformIO recognizes the USB connection to your ESP32 board automatically. In case of issues, refer to [upload options](https://docs.platformio.org/en/latest/projectconf/section_env_upload.html)

## Upload via OTA (over the air)
This step **doesn´t work with a factory fresh ESP32 chip**. After first flashing with Grbl_Esp32 this is a quite useful feature, because the machine could be flashed without physical access to the hardware.

Prerequisites
* Grbl_Esp32 flashed for the first time
* OTA enabled in Grbl_Esp32 
* Router, security, ... set up
* Antenna connected, where applicable
* Grbl_Esp32 Web UI accessible via WIFI
* Take a test ride with manual firmware upload via Web UI to be sure it worked once

Having said this, add these lines to your **platformio.ini** file in the main folder

```
[env]
upload_protocol = espota
upload_port = 192.168.xx.xx
```

The **upload_port** is the IP address of your machine.

Click **PlatformIO::Upload** button in the blue ribbon

```
Uploading: [============================================================] 99%
Uploading: [============================================================] 99%
Uploading: [============================================================] 100% Done...


13:31:35 [INFO]: Waiting for result...
13:31:36 [INFO]: Result: OK
13:31:36 [INFO]: Success
```
## Upload via ESP32 Web UI
Once the ESP32 Web UI is working, you can also upload the generated **firmware.bin** file [via Web UI](https://github.com/bdring/Grbl_Esp32/wiki/ESP3D-Web-UI-for-Grbl_ESP32#ota-over-the-air-firmware-uploads).

<img src="https://github.com/JensHauser/Grbl_Esp32_JH/wiki/images/WindowsExplorerFirmware.png" width="75%">

### Hints
* Potentially adjust your PCs firewall to allow incoming traffic ([issue](https://github.com/bdring/Grbl_Esp32/issues/767))
* Test the ESP32 connectivity. The expected result, e.g. by connecting via USB cooenction looks like [this](https://github.com/bdring/Grbl_Esp32/wiki/Compiling-the-firmware#startup-info)
* Could be helpful to archive a well working firmware.bin file, together with a working repository, as a backup. Just in case s.th. is getting weird and you need get back to a recently defined starting point

# Where to go from here
* [Grbl_Esp32 wiki](https://github.com/bdring/Grbl_Esp32/wiki)

# Common FAQ
* the **main** branch is the stable environment, which you´ll see when opening the GitHub website. There are other branches like **devt** or ones to try specific features.

***
# Unsorted wiki enhancements, depending on user interest
- [ ] Update Grbl_Esp32
- [ ] Update ESP32 firmware (current version AT 2.1)
- [ ] Fork Grbl_Esp32 and maintain own programming with GitHub
- [ ] Simple program, e.g. small user defined function (header, .c file)