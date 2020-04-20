# Using the Servo Axis Feature

The servo axis feature allows you to use a hobby servo as an axis that is fully coordinated with stepper motors. Here is a link to a short video about the feature. You can use this feature on any and all axes.

https://www.youtube.com/watch?v=mBn_ktAaM_M

![](http://www.buildlog.net/blog/wp-content/uploads/2019/02/20190219_095155.jpg)

## Setup

**Step 1:** Add **#define USE_SERVO_AXES** to your machine definition file.

**Step 2:** In your machine definition file you need to define the I/O pins you want to use for the PWM and the  millimeter range you want to map to the servo range. An example is shown below.  follow the same format for each axis you want. 

```
        // Required
	#define SERVO_Z_PIN 		GPIO_NUM_14
	#define SERVO_Z_RANGE_MIN	0.0
	#define SERVO_Z_RANGE_MAX	30.0

       // advanced options (see below)
       #define SERVO_Z_HOMING_TYPE            SERVO_HOMING_TARGET // during homing it will instantly move to a target value
       #define SERVO_Z_HOME_POS               SERVO_Z_RANGE_MAX // move to max during homing
       #define SERVO_Z_MPOS                   false           // will not use mpos, uses work coordinates
       #define SERVO_Z_DISABLE_ON_ALARM       true;
       #define SERVO_Z_DISABLE_WITH_STEPPERS  true;
		
```

### Direction Reversal

You can reverse the direction of the servo just like you do with a stepper motor using the $3 setting.

### Calibration

Calibration of the end points can be done with existing Grbl settings. This can help with servos that work outside the default PWM pulse range of 0.001sec to 0.002sec or if you need to tweak the range of the servo.

The \$10x settings are used for stepper motor resolution which does not apply to servo motors, so this is used to calibrate the PWM signal for the low end of the travel range. It is used like a percentage. \$102=95 would apply 95% to the lower pulse length and change it from the default of 0.001 to 0.00095.

The $13x settings are used for the upper end of the pulse range. This is normally used for max travel, but that is applied to servos in a different way. It applies a percentage to the upper end of the pulse range, just like the lower end example.

You can only use the range of 20% to 180%. If you get errors like **[MSG:Servo cal ($132) Error: 300.0000 s/b between 20.00 and 180.00]**, it means you are outside that range. To fix this error send $102=100 to reset it to 100%

**Note:** Be careful, that your calibration values do not cause the servo to push against the physical range of the servo. It will damage the servo. If it is pushing against the physical stop, the servo will vibrate and get warm. Eventually it will overheat and fail. 

Z Axis Example

Start with $103=100 and $132=100. This would be 100% (no change) for both ends of travel. Use $102 to the lower end of travel and $132 to adjust the upper end of travel.

### Optional behaviors

These are set in the the machine definition file.

**Homing:**

```
#define SERVO_Z_HOMING_TYPE SERVO_HOMING_OFF  // default ... nothing happen during homing
// or
#define SERVO_Z_HOMING_TYPE SERVO_HOMING_TARGET // goes to a specific location during homing
#define SERVO_Y_HOME_POS 5.0 // this is the location```
```

**Alarms:** You can have the servo disable (manually movable) when the system is in alarm mode.

```
#define SERVO_Z_MPOS            false   // will not use mpos, uses work coordinates
```

**Stepper Disable:** You can have the servos hold position or disable during alarm and stepper disable states
```
#ifdef SERVO_Z_DISABLE_ON_ALARM        true;
#define SERVO_Z_DISABLE_WITH_STEPPERS  true;
```

### Usage

The range of the servo is mapped across the minimum and maximum axis positions given to the servo. If you go above or below the min and max on the axis, the servo will only go to the min or max. For example if you map an axis to 0mm to 25mm, the servo will never move less than the 0mm position. If you send it to -10mm, Grbl will say the axis is at -10mm, but the servo will only go as far as you set it up to go. If you then move it to 10mm, the servo will not move until the axis gets above 0mm.

These positions are in the current work coordinate system. If you set an offset by zeroing an axis (or other methods) the servo will move if required. If you have no offset with the servo at 10mm and zero the axis, the servo will immediately move to the 0mm position. This is a method you can use to have the servos move to a specific location at turn on.

### Setting Speed

You can control the speed and acceleration of a servo, just like you can a stepper motor. The $110-$115 settings will control the max speed and the $120-$125 will control the acceleration. You can then control its speed (feedrate) though gcode, like any other axis.

It is a little trickier to tune the max speed and acceleration than a stepper motor. The servo will have its own max speed and acceleration. If you try to go faster, the servo will still work, but won't be able to keep up with the speed Grbl expects it to be running at. If the feedrate is slower than the servo's natural max. speed, the servo will follow that slower speed. The best approach is to slowly increase the speed until the servo does not appear to go any faster than the previous setting.

### Important Things to Consider

Keep in mind that most servos are a lot less accurate than stepper motors. They also might overshoot or jitter a bit. You can buy them form less than $2 to hundreds of dollars. You get what you pay for. 

With that said, they are great for things that don't need to be too accurate, but still coordinated with the motors. Things like pens for drawing bots, dust shoes lift, etc. are good examples.
