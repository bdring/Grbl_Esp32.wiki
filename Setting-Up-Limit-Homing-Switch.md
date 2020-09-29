## Setting up Limit/Homing Switches

### Overview

**Note:** This page is a work in progress and will be added to as time permits and questions arise. Thanks for your patience

This page is designed to help newbies have basic success with homing. If you are a newbie, please start with a basic setup. Don't go with double ended switches, hard limits, etc. in your first go. It will be much easier to debug.

A typical homing sequence works like this. The machine will move towards a switch at a relatively rapid rate. Once it detects the switch it will back off the switch and rehome at a slower rate to get a more accurate home position. It then backs off the switch. The machine work position is then set. Homing can be done one axis at a time or several axes can be done at one time. The default is one axis at a time.

All CNC machine should have homing switches. It makes sure your machine knows where it is in the machine space. If you have an issue or just want to exactly return to a position home switches are required.

[Here is a YouTube video](https://www.youtube.com/watch?v=fGtbkVJBXyE) I did a while ago that might help you understand some of the concepts.

#### Switch Types

The default circuit is an I/O pin with an internal pullup resistor. Some pins don't have internal pull ups and will need an external pull up.

##### Mechanical Switches

<img src="https://user-images.githubusercontent.com/189677/74755732-312f0500-5239-11ea-8399-b37bb3c0c844.jpg" width="240">

A variety of switch types can be used, but generally they will be either normally open (N.O.) or normally closed (N.C.) or have both types of contacts. I tend to recommend normally open switches for newbies. These switches would complete a connection when pushed. This is the default type for Grbl. They are a little more forgiving if you accidentally send an output signal to them when programming. An output signal sent to a closed switch would likely permanently damage the ESP32. 

Normally closed are considered more fail safe because a break in wiring will trigger the switch. They are also a little more robust against noise when in the closed state if they close to ground.

Use a switch with good mechanical mounting. It helps to have a little overtravel after actuation because Grbl may over travel a bit in the search phase. It is also a good idea to have a mechanical stop that the axis can crash into if the switch fails to stop the motion.

There are a lot of 3 (3) switches available (amazon, eBay, AliExpress) for 3D printers. One of the wires is a positive voltage, so an LED on the switch will indicate when it is pushed. You can generally use them in a (2) wire mode. Just use a meter to see which wires connect when the switch is pushed. For example the switch shown below would wire the red and white wires the the controller.

<img src="http://www.buildlog.net/blog/wp-content/uploads/2020/05/rwb_sw.png" width="300">

**Electronic Switches**

<img src="https://user-images.githubusercontent.com/189677/74755761-3b510380-5239-11ea-8b81-44fe8aa9bcf3.jpg" width="240">
<img src="https://user-images.githubusercontent.com/189677/74755786-4310a800-5239-11ea-94b4-ca06405c1e10.jpeg" width="240">

These are typically optical or proximity switches. You generally need to provide these with power ground. Be sure they are compatible with the 3.3V max input to the ESP32. Check the output levels in the open and activated state.

#### Wiring

...coming soon

#### Noise Filtering

Electrical noise can cause false readings. The noise is typically short, low energy spikes that can be reduced in various ways.

Start with good wiring practices. Use a separate signal and ground wire for each switch. Twist that pair of wires at about 1-2 per twist. You could also use shielded wire with the shield ground at the controller side only. Keep wires as short as possible and away from motor wires.

<img src="http://www.buildlog.net/blog/wp-content/uploads/2020/04/twisted.jpg" width="300">

<img src="http://www.buildlog.net/blog/wp-content/uploads/2020/04/twist_shld.jpg" width="300">

You could add an RC filter to the the switch.

<img src="http://www.buildlog.net/blog/wp-content/uploads/2020/04/rc.png" width="480">

You could enable software debouncing. This causes the firmware to ignore very short pulses. This is enabled with `#define ENABLE_SOFTWARE_DEBOUNCE` in [config.h](https://github.com/bdring/Grbl_Esp32/blob/master/Grbl_Esp32/config.h)

Optional: Change to normally closed (N.C.) switches. Normally closed switches normally have low impedance connection to ground, which is harder to impart noise to. You could still have a noise issue when they open. You need to change the $5 setting for this. You can use N.C. switches when you use more than one switch per axis by putting them in a single wire loop through those switch. This loop may be more susceptible to noise though.

#### Machine Definition

You need to map switches to ESP32 pin numbers. You can map up to 2 switches per axis on up to 6 axes. Here are some examples.

```C++
#define X_LIMIT_PIN             GPIO_NUM_17
#define Y_LIMIT_PIN             GPIO_NUM_4
#define Y2_LIMIT_PIN            GPIO_NUM_2
#define Z_LIMIT_PIN             GPIO_NUM_32

```

#### Settings

There is more on the use of these settings in the text below.

- $3 (This sets the direction of travel of the axes)
- $5 (This inverts the switch logic for normally open and normally closed switches)
- $20 (soft limits)
- $21 (hard limits)
- $22 ($22=0 disables homing $22=1 enables homing)
- $23 (Homing search direction invert bit mask)
- $24 (The feed rate during the slower locate phase)
- $25 (The faster search feed rate )
- $26 (Switch debounce delay) This sets a little delay between homing phases to let the switch settle.
- $27 (Retract distance)

#### Firmware Options

Newbie, please initially stay away from these option

...partial list

- **#define HOMING_INIT_LOCK** If defined Grbl will start in alarm mode until home or the alarm is cleared with **$X**
- **$Homing/Cycle0** (0 through 5) This Setting tells Grbl the order of axes to home and how many to home in each cycle. Examples: $Homing/Cycle0=Z to home Z on the first cycle and $Homing/Cycle1=XY to home X and Y on the second cycle.
- **#define N_HOMING_LOCATE_CYCLE 1** This is the count of pull off re-homes it does for improved accuracy. Typically a value of 1 is used. You can do up to 128. You can also change it to 0 if you just want the initial search to set the home position
- **#define HOMING_SINGLE_AXIS_COMMANDS** This enables the $HX, $HY single access homing commands. Grbl_ESP32 has this enabled by default. If you have a machine like a delta, you may want to disable this.
- **#define HOMING_FORCE_SET_ORIGIN** Normally Grbl sets it's machine work area in negative space (not defined), so if you have a 300mm X axis max travel and that axis homes in the negative direction. After homing your position will be -300 (plus whatever you pull off value is). This throws off a lot of newbies. They want their machine to be zero'd after homing. In reality you don't zero in machine space you zero work spaces like G54.  ([watch the video](https://www.youtube.com/watch?v=fGtbkVJBXyE))
- **#define LIMITS_TWO_SWITCHES_ON_AXES** This allows you to put a limit switch on both ends of the axis. They are connected to the same I/O pin. This lets Grbl know that if a switch is activated before homing, there is no way to know which way to back off the switch.
- **#define INVERT_LIMIT_PIN_MASK**
- **#define CHECK_LIMITS_AT_INIT**
- 

### First Tests

I strongly suggest doing your initial testing from the USB/Serial port. It is much easier to see all the original messages and status.

##### Switch Activation

The first thing to do it to check that the switches are reporting correctly. Manually move the machine axes so no switches are being activated by an axis. Send **?** to get the current status. It should report something like this. 

`<Alarm|WPos:0.000,-0.000,0.000|Bf:15,128|FS:0,0>`

Now manually activate one of the switches. It should look something like this.

`<Alarm|WPos:0.000,-0.000,0.000|Bf:15,128|FS:0,0|Pn:X>`

The thing you are looking for is the **Pn:X** (or whatever axis you activated) part of the status. You can ignore everything else. You need to see no Pn: in your status without switches push and the correct Pn: status for each axis switch activated. Pn: will report the XYZABC axis letters and also PDRHS (Probe,Door,Reset,Hold,Start). You want to make sure **no switches** are reporting when the limit are not activated.

If you see all switches reporting in the Pn: status when no switches are being activated something is inverted. The $5 setting inverts the switch reporting status. $5 can be either $5=0 or $5=1. Swap the $5 value if you are not seeing the correct status. Recheck the status of no switch activated and all switches individually activate. Do not move on the the next step until you are getting correct status.

##### Axis Movement Directions

The next thing to do is check that the axes move in the right direction. If you send it a move in the positive direction, does the axis move in the positive direction. Here is a sequence I like to use.

First send **$X** to clear any alarms. Send **G91** to put the machine in incremental mode. The machine will just respond with **OK**, and not move. Now each time you send something like **G0X2** it will move 2 units in the positive direction. If you send **G0X-2** it should move 2 units in the negative direction. Use a short move for each axis to make sure they all move in the correct direction.

If any axes move in the wrong direction, there are 2 ways to fix this. The first is with the $3 setting. The $3 setting is a bit mask of the axis directions. The bit mask is in this binary format (00CBAZYX). For Example: If you want to change the direction of the Z axis you would only change that bit. If you start with **$3=0** you would change it to **$3=4**.

The other way to to change the stepper motor wiring. You would swap the wires on **only one** coil of the motor going the wrong way. While this is a little more work, it is nice to have **$3=0** be correct and easy to remember if you ever reset the settings. Note: on machines with 2 motors on an axis, fixing the wiring is the only way to fix the direction.

##### Homing Direction

The axes can home in any direction you prefer. For example: it is common on a lot of routers to home X and Y in the negative direction and Z in the positive direction. This is controlled with the **$23** setting. It is also a bit mask of the axes (00CBAZYX). A bit value of 0 searches for the switch in a positive direction. so a machine that should home negative for X and Y and positive for Z would set a bit mask of 00000110 or 6. Send **$3=6**.

#### Homing Test Setup

Make sure the following settings are in right.

- $20=0 (Turn of soft limits)
- $21=0 (Turn off hard limits)
- $22=1 (Enable homing)
- $24=100 (a slow homing feed rate)
- $25=200 (a slightly faster search rate)
- $27=3 (set homing switch pull off  to 3mm)

##### Homing Test

Homing is done using the **$H** command. By default you can also use single axis homing with **$HX**, etc. Single axis homing is good for testing, so I will assume it is enabled

Be ready to kill the power or hit the ESP32 reset button. Send **$HZ**. The axis should move towards the limit switch, touch it, back off and repeat at a slower speed. 

If it just does a short slow move and issues an **ALARM 8**. It means Grbl_ESP32 detected an activated switch before homing and tried unsuccessfully to clear the switch by backing off. Note: If you have switches at both ends of the axis (set in firmware) Grbl will not know which way to back off and immediately issue the **ALARM 8**.

##### Tuning

Once you have basic homing working, you can tune some values to get better performance. Make sure the $27 pull off is fully clearing the switch. Play with the $24 and $25 speeds. It is nice to have a relatively quick search phase followed by a slow second locate phase,

### Advanced Topics

#### Dual Switches

You can put switches on both ends of your axis. They would connect to the same input pin. If you are using N.O. switches, they should be wired in parallel. If you use N.C. switches they should be wired in series. Most forms of electronic switches probably cannot be used in this mode.

![](https://user-images.githubusercontent.com/189677/82926573-085b9180-9f45-11ea-82ac-c3687a239665.png)

There is currently no way to use multiple I/O pins for a single axis.

#### Soft Limits

Soft limits use Grbl's internal position values to determine if the the motion will crash into the ends. It uses the max travel ($13x) to determine this. This is a nice feature, but if a motor has become no longer synchronized with the motion, it will not be accurate.

#### Hard Limits

Hard limits use the switches to stop Grbl if it hards a limit switch. This is a good fail safe setup, but it does an immediate uncontrolled stop. You must rehome before you can use the machine again. Also, CNC machines tend to create a lot of electrical noise when running and can cause false limit switch triggers. Test your machine a lot before using this mode.









