# Machine Hardware and Electronics

## Motors

|Axis | Motor | Voltage | Specs |
|-----|-------|---------|-------|
| X1  | Ametek Pittman M14437A170 | 24V |
| X2  | Ametek Pittman M14437A170 | 24V |
| Y   | Ametek Pittman M14437A170 | 24V |
| Z   | maxon DC motor 148877 732925 | 48V | https://www.maxongroup.com/maxon/view/product/motor/dcmotor/re/re40/148877 |

## Encoders and axis movement

|Axis | Encoder Counts per rev | Motor Pulley teeth | Pinion pulley teeth | Pinion teeth | Rack TPI | Encoder counts per inch |
|-----|-----------------------:|-------------------:|--------------------:|-------------:|---------:|----------------------------:|
| X1   | 512                    |                    |                     |              |          | |
| X2   | 512                    |                    |                     |              |          | |
| Y   | 512                    |                    |                     |              |          | |
| Z   | 512                    |                    |                     |              |          | |

All encoders are `HEDL-5540 I11` `1310A`.

## Homing switches
The homing switches are hall effect sensors, all Honeywell `SS441-s04` (https://sensing.honeywell.com/honeywell-sensing-hall-effect-digital-position-ics-ss400-series-ss500-series-datasheet-32320997-b-en.pdf).  There is no stock homing switch on the Z azis.  We are using a Littlefuse `55140` 03H02A` `18320` (https://www.littelfuse.com/~/media/electronics/datasheets/hall_effect_sensors/littelfuse_hall_effect_sensors_55140_datasheet.pdf.pdf) to create one.  These Hall effect sensors are similar.

## Spindle brake
The spindle brake is pneumatic, controlled via a 24V solenoid.  We've measured the solenoid to draw 25.1mA when activated.

# Electronics 

## Homing switch circuit
The homing switches are 3-wire hall effect sensors as described above, operating voltage between 5VC and 24VDC and capable of sinking 10mA.  A typical digital input circuit would have a 10k pull up resistor on the signal pin.  In our case this would be difficult with 5V, since the Mesa `7i37TA` has 4.7k of series resistance.  We could use a 1k pull up resistor to get above the 4VDC threshold the Mesa card has to activate the input, but this leaves us with little margin for error or noise.  Using a lower resistance starts to get close to the operating current of the sensor.  Since we already have 24VDC on board to run the spindle Z brake solenoid, we can use 24VDC with a 10k pull up resistor, giving us a ~7VDC "off switch" voltage and 0VDC "on switch" voltage.

This circuit could perhaps be simplified by inverting the logic.  In general the behavior we want from limit+home switches is that a cut wire/loss of power should act like an "on switch" state.  Since we are only using these switches for homing this is not a significant concern, but in the event we wanted to add limit functionality it would be nice to be able to do so without changing the circuit while still having the desired limit behavior.  This leads us to the circuit diagram shown below:

TODO: example limit circuit

|State | Voltage |
|-----|-------|
| on switch  | ~0V |
| off switch  | ~7V |
| no power  | ~0V |
| all wires cut  | ~0V |

Since the 7i37TA treats 0V as `true`, we invert the signals in the Hal configuration for the limit switches.

We've created one of these circuits for each axis on a perf board.