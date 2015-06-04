Tharp is an inverse kinematics solver and robot controller for Johnny-Five. Tharp makes hard things easy.

To use Tharp you first define your kinematic system using Tharp.Chain. Once you have each chain defined you can group them under a Tharp.Robot. Once all that is done you can position the end effector of each chain and call Robot.Render. If all the chains can be solved the robot will move all the end effectors to their desired positions.

## Tharp Classes

#### **[Tharp.Chain()](chain)**
A Tharp chain will Wrap the actuators so that we have all the info and methods we need to define and solve for our the kinematic chain. [More info](chain)

#### **[Tharp.Robot()](robot)**
A Tharp Robot() will group chains, giving you a single object for managing the robot's orientation and making sure that all required chains can be solved before rendering the movement. [More info](robot)


## Tharp Helper Methods

#### **Tharp.radToDeg(radians)**
Returns degrees

#### **Tharp.degToRad(degrees)**
Return radians

#### **Tharp.solveAngle(a, b, c)**
Given three sides this will solve a triangle using law of cosines
- **@param {Number} a**: An adjacent side's length
- **@param {Number} b**: The other adjacent side's length
- **@param {Number} c**: The opposite side's length

Returns the angle in radians

#### **Tharp.findValidAngle(radians, range)**
Given an angle in radians and a range in degrees this will find the correct quadrant for the servo to return the correct angle.

Returns the angle in degrees unless no solution can be found. In which case an error is returned.
