Tharp is an inverse kinematics solver and robot controller for Johnny-Five. Tharp makes hard things easy.

To use Tharp you first define your kinematic system using Tharp.Chain. Once you have each chain defined you can group them under a Tharp.Robot. Once all that is done you can position the end effector of each chain and call Robot.Render. If all the chains can be solved the robot will move all the end effectors to their desired positions.

#### **Tharp.Chain()**
#### **Tharp.Robot()**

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
