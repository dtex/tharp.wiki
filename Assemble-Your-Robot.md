Some robots may come preassembled. For those that do not, follow the manufacturers instructions for assembling your robot. When installing the actuators you should make every effort to ensure that it is positioned in such a way that the joint will be allowed the maximum range of motion. First make sure your servo is set to 90°. This script can help with that.

### align.js
````javascript
var five = require("johnny-five");
var board = new five.board();

board.on("ready", function() {
  var servo = new five.Servo(process.argv[2]);
  servo.to(90);
});
````
Then to set the servo attached to pin 11 to 90° run this command:
````bash
$ node align 11
````
Once your servo is set to 90° you can align it for mounting. In the example on the left the servo has been installed with 90° at a right angle to the robot. This leaves some of the servo's range unusable and other areas unreachable. In the example on the right, when the servo is at 90° the servo is centered in the ideal range which gives us more freedom of movement.

Previous: [Get Oriented](Coordinate-Spaces) - Next: [Align Your Servos](Align-Your-Servos)