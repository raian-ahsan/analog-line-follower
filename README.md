# Analog Line Follower

A line-following robot with no microcontroller and no code. Two light sensors, one LM358 and two transistors make every steering decision in hardware.

<p align="center"><img src="images/robot.jpg" width="420" alt="The assembled robot: breadboard, Li-ion cell and two driven wheels"></p>

Team project for EEE 4204 (Electronics I Lab), Islamic University of Technology, September 2026.

## How it works

1. **Sense.** Each side has a white LED and an LDR facing the floor. A black line reflects less light, so the LDR resistance rises.
2. **Convert.** The LDR sits in a resistor network with a 10 kΩ potentiometer, which turns the change in resistance into a change in voltage.
3. **Compare.** The LM358 is used as two comparators. Each sensor voltage goes to the non-inverting input of one comparator and the inverting input of the other.
4. **Drive.** Each comparator output switches a BC547, which switches one motor.
5. **Correct.** The robot turns, the sensors move relative to the line, and the loop repeats.

Because the comparator inputs are cross-coupled, the robot reacts to the *difference* between the two sensors, not to an absolute light level.

## Circuit

![Schematic drawn in Proteus](images/circuit.png)

In the simulation schematic, LEDs D3 and D4 stand in for the two motors. We tested the hardware the same way, checking the comparators with LEDs before connecting any motor.

![Sensor and comparator stage on the breadboard](images/breadboard.jpg)

## Parts

| Part | Quantity |
|---|---|
| LM358 dual op-amp | 1 |
| BC547 NPN transistor | 2 |
| LDR | 2 |
| White LED | 2 |
| 10 kΩ potentiometer | 2 |
| 1 kΩ resistor (sensor network) | 2 |
| 47 Ω resistor (LED current limit) | 2 |
| 10 Ω resistor (transistor base) | 2 |
| 100 µF capacitor (across each LED) | 2 |
| DC geared motor with wheel | 2 |
| Ball caster | 1 |
| 3.7 V Li-ion cell | 1 |

## Calibration

1. Fix the sensor height first. Changing it later shifts every reading.
2. Place both sensors over white and adjust the potentiometers until the two sensor voltages are close.
3. Move one sensor over the line and check that only the matching output switches. Repeat for the other side.
4. Recalibrate if the room lighting or the battery level changes noticeably.

## Result

The finished robot followed a black line on a white surface using only the analog circuit.

## Limitations and next steps

| Limitation | Possible fix |
|---|---|
| Output can chatter when the two sensor voltages are nearly equal | Add hysteresis with positive feedback |
| No flyback diodes across the motors | Add one diode per motor |
| BC547 has little current margin for a motor | Use a logic-level MOSFET |
| Room light affects the LDRs | Shield each LED and LDR pair |
| Motors and sensors share one supply | Filter or regulate the sensor supply |
