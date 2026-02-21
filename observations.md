
This is a hack to use the Voltera One for the dispensing of glue to mount diamonds 


```gcode
This is what I want for my movement 

G54
G0 X7.385 Y0
Z15
Z5
Z0.1
G1 Z0 F200
(Extrude a little material)

G0 Z5
X2.385
Z0.1
G1 Z0 F200
(Extrude a little material)

G0 Z5
X-2.615
Z0.1
G1 Z0 F200
(Extrude a little material)

G0 Z5
Z15
M5
G28
M30



This is the Voltera specific code:


(Axis Alignment)
V3 Z 
(starting position)
V1 X95 Y105
(start motor at 100 units)
V110 R100
(fast descent to near-surface position, surface at -0.6)
V1 Z-0.5 F100
(slow descent to working depth)
V1 Z-0.8 F20
(start moving slowly)
V1 X95 Y100 F50
(up to safe distance)
V1 Z3 F100
(turn off drill)
V110 R1
(go home)
V1 X0 Y0
```


## output from the Voltera software

```CNCjs 1.10.8 [Marlin]
Connected to /dev/tty.usbserial-V1_07_2065_240 with a baud rate of 250000
--start--
firmwareVersionReport: v1.6.0_batch6
log: Using hardcoded defaults for speed settings
log: Reading calibration settings, version V13
log: Serial number: V1-07-2065-240
log: batchNumber is 7
log: z-switch config: stronger spring
log: using z-switch: stronger spring
log: Resetting tool
log: Disable digital reads of the bed temperature pin
log: Motion buffer size: 16 moves (1152 bytes)
toolUpdate type:None version:1
homedStatusUpdate x:0 y:0 z:0
log: Endstop status
log:   status pin name
log:    open  20  right (x-min)
log:    open  65  back (y-min)
log:    open  19  top (z-max)
log:    open  64  z-switch (z-min)
log:    open  54  calibration plate (p-bot)
log:    open  56  tool switch (p-top)
log:    open  62  xy-positioner right (xy-min-x)
log:    open  60  xy-positioner left (xy-max-x)
log:    open  61  xy-positioner back (xy-min-y)
log:    open  63  xy-positioner front (xy-max-y)
log:    open  40  x-motor (x-lim)
log:    open  26  y-motor (y-lim)
log: starting
ready
bedTemperatureUpdate current:5.0 target:0.0 timeRemaining:0.0
log: Low-water mark for free memory, now at: 3294 bytes
log: High-water mark for stepper isr allowing serial interrupts, now at: 8us
log: High-water mark for stepper isr completed without triggering, now at: 16us
log: High-water mark for stepper isr completed without triggering, now at: 15666 tics
log: Low-water mark for stepper step timing, now at: 2000 tics
~~~log: Reset tool preparations
~~~toolUpdate type:Probe version:1
bedTemperatureUpdate current:22.0 target:0.0 timeRemaining:0.0
log: Low-water mark for free memory, now at: 3249 bytes
log: High-water mark for stepper isr allowing serial interrupts, now at: 12us
log: High-water mark for stepper isr completed without triggering, now at: 24us
client> G28.2 X Y Z
warning: Command is missing message validation fields, assuming raw input mode (i.e. bypassing message validation)
log: Reset tool preparations
log: homing axis: Y
log: Measure at switch: back (y-min)
log: Measurement: -6.476152
log: set Y-axis homed state to -1
homedStatusUpdate x:0 y:-1 z:0
log: homing axis: X
log: Measure at switch: right (x-min)
log: Measurement: -34.951202
log: set X-axis homed state to -1
homedStatusUpdate x:-1 y:-1 z:0
ok
positionUpdate x:0.000000 y:0.000000 z:22.000000 e:0.000000
log: Low-water mark for free memory, now at: 3192 bytes
log: High-water mark for stepper isr finished first set of steps, now at: 20us
log: High-water mark for stepper isr allowing serial interrupts, now at: 36us
log: High-water mark for stepper isr completed without triggering, now at: 76us
log: High-water mark for stepper step rate, now at: 5334steps/s
log: Low-water mark for stepper step timing, now at: 375 tics
log: X-axis motor was turned  on
log: Y-axis motor was turned  on
log: Z-axis motor was turned  on
log: top (z-max) TRIGGERED
eeder> M7
log: M-Commands
log:   Configuration, temperature control and Utility commands
log:
log: Utilities
log:   M400 - Finish all moves
log:   M93  - Manually control LEDs. Set the RGB LEDs using R[1-255] G[1-255] B[1-255]
log:
log: Temperature
log:   M105 - Output current temperature
log:   M141 - Append a temperature and duration to the heating profile (max 10 commands) -- M141 T200 D60
log:   M142 - Stop heating and discard heating profile
log:
log: Status
log:   M114 - Output status (planner and stepper position, queued moves, etc)
log:   M115 - Output version string
log:   M119 - Output limit switch status
log:   M125 - Output current Probe status to serial port
log:
log: Motors
log:   M17  - Enable (Power) all stepper motors
log:   M18  - Disable motors until next move -- M18 X Y Z E or M18 for all
log:          set inactivity timeout in seconds -- M18 S60, S0 to disable
log:
log: Configuration
log:   M500 - write configuration to EEPROM
log:   M501 - read (ie. reset) configuration from EEPROM
log:   M502 - revert to factory defaults (still need to write to EEPROM)
log:   M503 - output configuration
log:
log: Infield Upgrades
log:   M601 - z-switch replacement (S0 original, S1 stronger spring, S-1 use default) -- M601 S1
log:
log: Internal use
log:   M92  - Set axis steps per unit - same syntax as G92
log:   M520 - output calibrated positions and factors
log:   M906 - output driver current settings
log:   M201 - Set max acceleration in units/s^2 for print moves (M201 X1000 Y1000)
log:   M203 - Set maximum feedrate that your machine can sustain (M203 X200 Y200 Z300 E10000) in mm/sec
log:   M204 - Set default acceleration: S normal moves T filament only moves (M204 S3000 T7000) in mm/sec^2
log:          also sets minimum segment time in ms (B20000) to prevent buffer under-runs and M20 minimum feedrate
log:   M205 - advanced settings:  minimum travel speed S=while printing T=travel only,  B=minimum segment time X= maximum xy jerk, Z=maximum Z jerk, E=maximum E jerk
log:
ok
feeder> M9
log: M-Commands
log:   Configuration, temperature control and Utility commands
log:
log: Utilities
log:   M400 - Finish all moves
log:   M93  - Manually control LEDs. Set the RGB LEDs using R[1-255] G[1-255] B[1-255]
log:
log: Temperature
log:   M105 - Output current temperature
log:   M141 - Append a temperature and duration to the heating profile (max 10 commands) -- M141 T200 D60
log:   M142 - Stop heating and discard heating profile
log:
log: Status
log:   M114 - Output status (planner and stepper position, queued moves, etc)
log:   M115 - Output version string
log:   M119 - Output limit switch status
log:   M125 - Output current Probe status to serial port
log:
log: Motors
log:   M17  - Enable (Power) all stepper motors
log:   M18  - Disable motors until next move -- M18 X Y Z E or M18 for all
log:          set inactivity timeout in seconds -- M18 S60, S0 to disable
log:
log: Configuration
log:   M500 - write configuration to EEPROM
log:   M501 - read (ie. reset) configuration from EEPROM
log:   M502 - revert to factory defaults (still need to write to EEPROM)
log:   M503 - output configuration
log:
log: Infield Upgrades
log:   M601 - z-switch replacement (S0 original, S1 stronger spring, S-1 use default) -- M601 S1
log:
log: Internal use
log:   M92  - Set axis steps per unit - same syntax as G92
log:   M520 - output calibrated positions and factors
log:   M906 - output driver current settings
log:   M201 - Set max acceleration in units/s^2 for print moves (M201 X1000 Y1000)
log:   M203 - Set maximum feedrate that your machine can sustain (M203 X200 Y200 Z300 E10000) in mm/sec
log:   M204 - Set default acceleration: S normal moves T filament only moves (M204 S3000 T7000) in mm/sec^2
log:          also sets minimum segment time in ms (B20000) to prevent buffer under-runs and M20 minimum feedrate
log:   M205 - advanced settings:  minimum travel speed S=while printing T=travel only,  B=minimum segment time X= maximum xy jerk, Z=maximum Z jerk, E=maximum E jerk
log:
ok
feeder> M5
log: M-Commands
log:   Configuration, temperature control and Utility commands
log:
log: Utilities
log:   M400 - Finish all moves
log:   M93  - Manually control LEDs. Set the RGB LEDs using R[1-255] G[1-255] B[1-255]
log:
log: Temperature
log:   M105 - Output current temperature
log:   M141 - Append a temperature and duration to the heating profile (max 10 commands) -- M141 T200 D60
log:   M142 - Stop heating and discard heating profile
log:
log: Status
log:   M114 - Output status (planner and stepper position, queued moves, etc)
log:   M115 - Output version string
log:   M119 - Output limit switch status
log:   M125 - Output current Probe status to serial port
log:
log: Motors
log:   M17  - Enable (Power) all stepper motors
log:   M18  - Disable motors until next move -- M18 X Y Z E or M18 for all
log:          set inactivity timeout in seconds -- M18 S60, S0 to disable
log:
log: Configuration
log:   M500 - write configuration to EEPROM
log:   M501 - read (ie. reset) configuration from EEPROM
log:   M502 - revert to factory defaults (still need to write to EEPROM)
log:   M503 - output configuration
log:
log: Infield Upgrades
log:   M601 - z-switch replacement (S0 original, S1 stronger spring, S-1 use default) -- M601 S1
log:
log: Internal use
log:   M92  - Set axis steps per unit - same syntax as G92
log:   M520 - output calibrated positions and factors
log:   M906 - output driver current settings
log:   M201 - Set max acceleration in units/s^2 for print moves (M201 X1000 Y1000)
log:   M203 - Set maximum feedrate that your machine can sustain (M203 X200 Y200 Z300 E10000) in mm/sec
log:   M204 - Set default acceleration: S normal moves T filament only moves (M204 S3000 T7000) in mm/sec^2
log:          also sets minimum segment time in ms (B20000) to prevent buffer under-runs and M20 minimum feedrate
log:   M205 - advanced settings:  minimum travel speed S=while printing T=travel only,  B=minimum segment time X= maximum xy jerk, Z=maximum Z jerk, E=maximum E jerk
log:
ok
> V110 R1
log: Preparing tool
log: Set drill rotation speed to 0
log: Sending R0 0
log: Tool confirmed message received, (9 signals seen in 29 reads)
log: homing axis: Y
log: Measure at switch: back (y-min)
log: Measurement: -121.556243
log: set Y-axis homed state to -1
homedStatusUpdate x:0 y:-1 z:0
log: homing axis: X
log: Measure at switch: right (x-min)
log: Measurement: -51.969432
log: set X-axis homed state to -1
homedStatusUpdate x:-1 y:-1 z:0
log: homing z-axis
log: Move to z-switch's x,y position
log: Measure at switch: z-switch (z-min)
error: Unable to move to z-switch (z-min), switch did not trigger
error: Unable to measure at z-switch (z-min), switch did not trigger during initial approach
error: Unable to home z-axis, could not measurez-switch (z-min)
ok
positionUpdate x:4.506823 y:8.003695 z:-22.000000 e:0.000000
log: Low-water mark for free memory, now at: 1780 bytes
log: Z-axis motor was turned  on
log: top (z-max) open
~~~log: Reset tool preparations
~~~log: Drill could not be explicitly stopped because it is not mounted
~~~toolUpdate type:None version:1
log: tool switch (p-top) open
client> M112
ok
client> G28.2 X Y Z
log: Reset tool preparations
~~~log: Reset tool preparations
~~~toolUpdate type:Drill version:1
error: Unable to move to top (z-max), switch did not trigger
log: set Y-axis homed state to 0
homedStatusUpdate x:-1 y:0 z:0
log: homing axis: Y
log: Measure at switch: back (y-min)
error: Unable to perform movement, tool detached
error: Unable to measure at back (y-min), switch did not trigger during initial approach
error: Unable to home Y-axis
ok
positionUpdate x:4.506823 y:-160.000000 z:22.000000 e:0.000000
log: tool switch (p-top) TRIGGERED
client> G28.2 X Y Z
log: Reset tool preparations
log: Set drill rotation speed to 0
log: Sending R0 0
log: Tool confirmed message received, (9 signals seen in 29 reads)
log: Drill stopped
error: Unable to move to top (z-max), switch did not trigger
log: homing axis: Y
log: Measure at switch: back (y-min)
error: Unable to move to back (y-min), switch did not trigger
error: Unable to measure at back (y-min) switch, switch did not trigger during second approach
error: Unable to home Y-axis
log: Limit switch triggered unexpectedly, cleaning up, before reporting error
log: set X-axis homed state to 0
homedStatusUpdate x:0 y:0 z:0
log: Reset tool preparations
log: Set drill rotation speed to 0
log: Sending R0 0
log: Tool confirmed message received, (9 signals seen in 30 reads)
log: Drill stopped
error: Unable to complete movement, back (y-min) triggered at Y=-8.974108
error: Unable to complete movement, back (y-min) triggered at Y=-0.035616
log: Note: the following switch statuses are read direct from the switches, if they do not match the error above then a switch may be triggering intermittently
log: Endstop status
log:   status pin name
log:    open  20  right (x-min)
log:    TRIGGERED  65  back (y-min)
log:    open  19  top (z-max)
log:    open  64  z-switch (z-min)
log:    open  54  calibration plate (p-bot)
log:    TRIGGERED  56  tool switch (p-top)
log:    open  62  xy-positioner right (xy-min-x)
log:    open  60  xy-positioner left (xy-max-x)
log:    open  61  xy-positioner back (xy-min-y)
log:    open  63  xy-positioner front (xy-max-y)
log:    open  40  x-motor (x-lim)
log:    open  26  y-motor (y-lim)
log: Flushing commands
log: Flushed 0 bytes
ok
positionUpdate x:4.506823 y:-3.000000 z:22.000000 e:0.000000
log: back (y-min) TRIGGERED
> V110 R1000
log: Preparing tool
log: Set drill rotation speed to 0
log: Sending R0 0
log: Tool confirmed message received, (9 signals seen in 30 reads)
log: homing axis: Y
log: Measure at switch: back (y-min)
log: Measurement: 0.004422
log: set Y-axis homed state to -1
homedStatusUpdate x:0 y:-1 z:0
log: homing axis: X
log: Measure at switch: right (x-min)
log: Measurement: -5.498506
log: set X-axis homed state to -1
homedStatusUpdate x:-1 y:-1 z:0
log: homing z-axis
log: Move to z-switch's x,y position
log: Measure at switch: z-switch (z-min)
log: Measurement: -16.995000
log: set Z-axis homed state to -1
homedStatusUpdate x:-1 y:-1 z:-1
log: Move to xy positioner
log: xyPositionerCenterX m1:37.675323 m2:30.699155 x:34.187240
log: xyPositionerCenterY m1:8.841951 m2:1.785236 y:5.313593
log: xyPositionerCenterX m1:37.665275 m2:30.648895 x:34.157085
log: xyPositionerCenterY m1:8.811893 m2:1.755178 y:5.283535
log: homing z-axis
log: set Z-axis homed state to 0
homedStatusUpdate x:-1 y:-1 z:0
log: resetting max z to default22
log: Move to z-switch's x,y position
log: Measure at switch: top (z-max)
log: Measurement: 20.969999
log: Measure at switch: z-switch (z-min)
log: Measurement: 3.881250
log: set Z-axis homed state to -1
homedStatusUpdate x:-1 y:-1 z:-1
log: distance between zMax and zSwitch is 17.088748
log: setting maximum Z position to 16.588748
log: Preparing tool -- completed full prepare
error: Unable to set rotation speed to 1000 percent, value is outside expected range
ok
positionUpdate x:4.506823 y:8.003695 z:16.588748 e:0.000000
log: Low-water mark for free memory, now at: 1718 bytes
log: High-water mark for stepper step rate, now at: 7690steps/s
log: Low-water mark for stepper step timing, now at: 259 tics
log: back (y-min) open
>
```