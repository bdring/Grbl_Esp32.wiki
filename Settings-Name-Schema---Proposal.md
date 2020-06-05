The new setting framework is looking good but we probably need a systematic framework for setting names.

_Note that this proposal requires very little change to the code that uses the settings; it primarily affects the new names that are presented to the user.  The only code change involves the motor-specific settings like stallguard, which are presented via a motor_settings[] array instead of an axis_settings[] array.  The settings that are legitimately axis-dependent remain unchanged_

WebUI 3.0 is moving toward a grouping of its parameters based on categories like HTTP, Telnet, and so on.

That suggests a hierarchical name structure.  If we follow that idea to its logical conclusion, we can structure the settings name space in a nice way.

One current problem is that the concepts of motors and axes are conflated; this becomes problematic for ganged axes.  The table below attempts to sort that out by splitting out motors and axes.

The full matrix of axes X parameters and motors X parameters is not shown below, only enough to illustrate the schema.  Everything else is shown in full.

_This schema interacts nicely with partial-match settings display.  You can use '/' in the match string to 
 make the "filter" more precise.  For example, you can ask for all the x-axis settings with $x/ .  Even though some of the names are longer, you only have to type part of the name to see the setting._

### Machine Settings

| Old Name | New Name |
|----------|----------|
|xStepsPerMm|x/StepsPerMm|
|yStepsPerMm|y/StepsPerMm|
|zMaxTravel|z/MaxTravel|
|aAcceleration|a/Acceleration|
|bMaxRate|b/MaxRate|
|xRunCurrent|m0/Current/Run|
|yHoldCurrent|m1/Current/Hold|
|zMicrosteps|m2/Microsteps|
|aStallguard|m3/Stallguard|
|RpmMin|GCode/MinS|
|RpmMax|GCode/MaxS|
|SpindleType|Spindle/Type|
|SpindleMaxPWM|Spindle/PWM/Max|
|SpindleMinPWM|Spindle/PWM/Min|
|SpindleOffPWM|Spindle/PWM/Off|
|SpindlePWMFreq|Spindle/PWM/Frequency|
|N0|GCode/Line0|
|N1|GCode/Line1|
|LaserMode|GCode/LaserMode|
|ReportInches|GCode/ReportInches|
|ArcTolerance|Gcode/ArcTolerance|
|JunctionDeviation|Gcode/JunctionDeviation|
|HomingPulloff|Homing/Pulloff|
|HomingDebounce|Homing/Debounce|
|HomingSeek|Homing/Seek|
|HomingFeed|Homing/Feed|
|HomingDirInvertMask|Homing/DirInvertMask|
|HomingEnable|Homing/Enable|
|HardLimits|Limits/Hard|
|SoftLimits|Limits/Soft|
|LimitInvert|Limits/InvertMask|
|StatusMask|Grbl/StatusMask|
|ProbeInvert|Probe/Invert|
|StepEnableInvert|Step/Invert|
|DirInvertMask|Step/DirInvertMask|
|StepInvertMask|Step/InvertMask|
|StepperIdleTime|Step/IdleTime|
|StepPulse|Step/PulseTime|

### Web Settings and Commands

| Old Name | New Name |
|----------|----------|
|NotificationTS|Notification/TS|
|NotificationT2|Notification/T2|
|NotificationT1|Notification/T1|
|NotificationType|Notification/Type|
|BTName|Bluetooth/Name|
|TelnetPort|Telnet/Port|
|TelnetOn|Telnet/Enable|
|HttpPort|Http/Port|
|HttpOn|Http/Enable|
|MyHostname|System/Hostname|
|ApChannel|AP/Channel|
|ApIP|AP/IP|
|ApPassword|AP/Password|
|FwInfo|Firmware/Info|
|SPIFFSSize|LocalFS/Size|
|FormatSpiffs|LocalFS/Format|
|RunLocalFile|LocalFs/Run|
|Notification|Notification/Setup|
|SendMessage|Notification/Send|
|SetUserPassword|WebUI/UserPassword|
|SetSystemMode|System/Restart|
|SysStats|System/Stats|
|ListAPs|WiFi/ListAPs|
|SetWebSetting|WebUI/Set|
|ListSettings|WebUI/List|
|RunSDFile|SD/Run|
|DeleteSDItem|SD/Delete|
|ListSDFiles|SD/List|
|SDStatus|SD/Status|
|RadioState|Radio/State|
|CurrentIP|WiFi/IP|
|StaParams|Sta/Setup|
|WebHelp|WebUI/Help|
|ApSSID|AP/SSID|
|StaMask|Sta/Netmask|
|StaGateway|Sta/Gateway|
|StaIPMode|Sta/IPMode|
|StaPassword|Sta/Password|
|StaSSID|Sta/SSID|
