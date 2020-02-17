## Setting up Limit/Homing Switches

### Overview

**Note:** This page is a work in progress and will be added to as time permits and questions arise. Thanks for your patience

This page is designed to help newbies have basic success with homing. If you are a newbie, please start with a basic setup. Don't go with double ended switches, hard limits, etc. in your first go. It will be much easier to debug.

A typical homing sequence works like this. The machine will move towards a switch at a relatively rapid rate. Once it detects the switch it will back off the switch and rehome at a slower rate to get a more accurate home position. It then backs off the switch. The machine work position is then set. Homing can be done one axis at a time or several axes can be done at one time. The default is one axis at a time.

All CNC machine should have homing switches. It makes sure your machine knows where it is in the machine space. If you have an issue or just want to exactly return to a position home switches are required.

[Here is a YouTube video](https://www.youtube.com/watch?v=fGtbkVJBXyE) I did a while ago that might help you understand some of the concepts.

#### Switch Types

...coming soon

#### Wiring

...coming soon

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
- $26 (Switch debounce delay)
- $27 (Retract distance)

#### Firmware Options

Newbie, please initially stay away from these option

...partial list

- **#define HOMING_INIT_LOCK** If defined Grbl will start in alarm mode until home or the alarm is cleared with **$X**
- **#define HOMING_CYCLE_0** (0 through 5) This tells Grbl the order of axes to home and how many to home in each cycle. 
- **#define N_HOMING_LOCATE_CYCLE 1** This is the count of pull off re-homes it does for improved accuracy. Typically a value of 1 is used. You can do up to 128. You can also change it to 0 if you just want the initial search to set the home position
- **#define HOMING_SINGLE_AXIS_COMMANDS** This enables the $HX, $HY single access homing commands. Grbl_ESP32 has this enabled by default. If you have a machine like a delta, you may want to disable this.
- **#define HOMING_FORCE_SET_ORIGIN** Normally Grbl sets it's machine work area in negative space (not defined), so if you have a 300mm X axis max travel and that axis homes in the negative direction. After homing your position will be -300 (plus whatever you pull off value is). This throws off a lot of newbies. They want their machine to be zero'd after homing. In reality you don't zero in machine space you zero work spaces like G54.  ([watch the video](https://www.youtube.com/watch?v=fGtbkVJBXyE))
- **#define LIMITS_TWO_SWITCHES_ON_AXES** This allows you to put a limit switch on both ends of the axis. They are connected to the same I/O pin. This lets Grbl know that if a switch is activated before homing, there is no way to know which way to back off the switch.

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

... coming soon

#### Soft Limits

... coming soon

#### Hard Limits

... coming soon









