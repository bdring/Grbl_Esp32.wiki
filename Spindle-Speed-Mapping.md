Next-generation Grbl_Esp32 includes a flexible way to control the relationship between GCode S values and spindle speeds.  Previously the mapping from S values to spindle speed was done with a combination of compile time variable and a few global settings with names like GCode/MinS, GCode/MaxS, Spindle/PWM/Frequency, Spindle/PWM/Off, Spindle/PWM/Min, and Spindle/PWM/Max.  The old scheme let you set up a minumum speed that applied for nonzero S value less than Spindle/PWM/Min, followed by a linear ramp from MinS to MaxS.  The code had stubs for a "piecewise linear" multi-segment mapping curve, but it was not implemented.

In the new scheme, each spindle (several can be configured at once) has its own multi-segment "speed map" that can do everything that the old scheme could do, and more, including piecewise-linear mapping.  The basis of the scheme is a text string that lists "inflection points" in a piecewise linear curve, as in this example:

0=0% 0=20% 4000=20% 8000=30% 16000=100%

Each entry is of the form **Svalue**=**spindle%**  .  **Svalue** is the value of GCode "S word" as in "M3 S1000".  **spindle%** is a percentage from 0 to 100% of the spindle's maximum speed or power.  It is tempting to think of both Svalues and spindle speed as RPM, but that is incorrect for some spindle types.  For example, a Laser "spindle" does not revolve, so "Revolutions Per Minute" is meaningless.  Furthermore, at the hardware level where spindles are actually controlled, the control signal can be in many different forms, with different units.  For example, a voltage-controlled spindle might have a 0 to 10V signal to set the speed, and the hardware that generates that 0-10V signal might in turn be controlled by a number from 0 to 1023.  The right way of think of **spindle%** is that 100% corresponds to the maximum value of the control signal, whatever it might be.

The example 

0=0% 0=20% 4000=20% 8000=30% 16000=100%

corresponds to this graph of S values (horizontal axis) to spindle% (vertical axis)

Each entry makes a point in the graph.  If S=0, the spindle speed is set to 0%, because of 0=0%.  If S is not 0, then the segment just to the left of the first point whose Svalue is greater that S is used.  The spindle speed is interpolated within that segment.

In this example, S=0 => 0%,  S>0 and <4000 => 20%, S>=4000 and <8000 is a linear ramp from 20% to 30%, S>=8000 and < 16000 is a linear ramp from 30% to 100%.  If S>= 16000, the maximum spindle% 100% is used.