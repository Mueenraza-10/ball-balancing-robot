# Ball Balancing Robot

A balancing platform that holds a ball at a commanded position on a tilting plate using closed-loop control.

## Mechanism

The platform is a three-leg parallel arrangement between a fixed bottom plate and a moving top plate. One leg is fixed and acts as the pivot, while the remaining two legs are actuated. Together they tilt the top plate about two axes. Tilting the plate changes the direction in which the ball rolls, and the controller adjusts the tilt continuously to bring the ball back towards the set point.

| Element | Detail |
| --- | --- |
| Bottom plate | Fixed base carrying the legs and the actuators |
| Top plate | Balancing surface on which the ball rolls |
| Legs | Three: one fixed pivot leg and two actuated legs |
| Degrees of freedom | Two, tilt about two axes |

## Scope

- Mechanical design of the two-axis tilting platform
- Sensing of the ball position on the top plate
- Closed-loop control to bring the ball to a set point and hold it there

## Repository Status

Design files, firmware and control code are being added progressively.

## Author

Mueen U Din - Mechatronics Engineering, Air University, Islamabad
