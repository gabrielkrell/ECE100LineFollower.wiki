We need to configure the sensors thresholds and the light strength.

## Configuring light strength with `light_config()`

This routine lets you adjust `LIGHT_POWER` by turning the knob.

 - Connect the HandyBoard, load main.lis, and run `light_config()`.  It displays a screen with the current strength and both sensors' values.
- Adjust the strength of the light with the knob.  Probably, put one sensor on the line and one off of it, and try to tune the knob so that you get the greatest difference.
- Save changes with the Start button, and quit with Stop.

## Configuring sensor strength with `sens_config()`

This routine recalculates sensor thresholds.

- Connect the HandyBoard, load main.lis, and run `sens_config()`.  The HandyBoard will display instructions and current sensor values.
- Place the left sensor over the tape and hit Start.
- Take the left sensor off the tape and hit Start.
- Place the right sensor over the tape and hit Start.
- Take the right sensor off the tape and hit Start.
The routine will recalculate and store values for each sensor's threshold.  It will also display those values.