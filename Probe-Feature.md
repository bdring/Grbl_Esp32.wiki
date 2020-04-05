![](http://www.buildlog.net/blog/wp-content/uploads/2020/04/Z_probe_0016.jpg)

## Probing

Here is a typical gcode sequence for a Z probe. There are other ways, but this one I feel is the most accurate. Many senders have this feature built in, including the WebUI, the question gets asked a lot.

Typically it is done in the Z direction, but any direction could be specified.

- Send...**G38.2 Z-5.0 F50** This tells Grbl to probe a maximum Z distance of -5mm at a speed of 50mm/min
- Receive...**[PRB: 0.000, 0.000, -15.621]** This is a typical response after touching the plate. This was the machine space location when it touched. The current location is probably a tiny bit lower due to the deceleration.
- Send...**G53 G0 Z-15.621** This tells Grbl to move to the actual probe location in machine space. This corrects for the overshoot.
- Send...**G10 L20 P0 Z3.00** This tells Grbl to zero the current work coordinate system (P0) to the thickness of your touch plate (3.00mm).