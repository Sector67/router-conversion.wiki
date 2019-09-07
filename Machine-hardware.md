# Machine Hardware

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
The homing switches are hall effect sensors, all Honeywell `SS441-s04`.  There is no stock homing switch on the Z azis, we'll be ordering a `SS441A` to create one. 

## Spindle brake
The spindle brake is pneumatic, controlled via a 24V solenoid.  We've measured the solenoid to draw 25.1mA when activated.  