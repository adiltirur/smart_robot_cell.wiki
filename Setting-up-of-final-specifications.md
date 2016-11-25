## Delta

|Functions|Units|Value|
|----|----|----|
|Torque|Nm|3.54|
|Upper Link Length|m|0.425|
|Lower Link Length|m|0.6|
|Base Triangle Side|mm|500|
|Inner arm mass|kg|0.354|
|Inner mass moment of Inertia|kg m|0.06|
|Outer arm mass|kg|0.2|
|Link mass|kg|0.3|
|TCP mass|kg|0.25|
|TCP Displacement|m|0.08|
|Motor axis min position|degree|-100|
|Motor axis max position|degree|200|
|Motor scan Time|ms|2|
|Motor reference Velocity|deg/s|2700|
|Motor maximum Velocity|deg/s|2500|
|Workspace volume|mm^3|500x500x150|
|Max reach in X|mm|750|
|Max reach in Y|mm|750|
|Max reach in Z|mm|800|


## Conveyor Belt
### Belt Specifications
Length = 2.5 meters
Width  = 0.7 meters
### Motor Specification
#### Rexroth-MSK030B-0900-NN-M1-UGO-NNNN
|Parameters|Units|Value|
|----|----|----|
|Maximum­ speed|rpm|9000|
|Standstill torque|Nm|0.4|
|Maximum­torque|Nm|1.8|
|Standstill current|A|1.5|
|Maximum current|A|6.8|
|Moment­of inertia|J|0.000013|

## ABB ROBOT
### Model
ABB IRB 1410

![1410 reachability](https://cloud.githubusercontent.com/assets/23011162/19916467/2a80957e-a0e0-11e6-9b26-71d3f4178720.jpg)

### End Effector

A multi purpose end effector which will have an electromagnet as a mechanism for pick and place and which will be able to do drilling operations.So this can be called as a modular end effector, which will be basically having a triangular plate and at the each corners of the triangle there will be a mechanism.So for the purpose of this project we will be using any two corners out of four, one will be a electromagnet and the other will be the drilling end effector.

## Inspection Unit/Cell
* Sharp IR Distance Measuring Sensor unit 10 to 80 cm - GP2Y0A21YK0F.
* Microsoft Life Cam 3000.
* METAL GEAR STANDARD SERVO Stall Torque (6.0V): 16kg/cm(Optional).
* TensorFlow based deep learning for component identification(optional).
* G-code Parser for identification of hole diameters and the component dimensions.
