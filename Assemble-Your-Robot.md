Some robots may come preassembled. For those that do not, follow the manufacturer's instructions for assembling your robot. When installing the actuators you should make every effort to ensure that it is positioned in such a way that the joint will be allowed the maximum range of motion. First make sure your servo is centered. This script can help with that.

### center.js
````javascript
var five = require("johnny-five");
var board = new five.board();

board.on("ready", function() {
  var servo = new five.Servo(process.argv[2]);
  servo.center();
});
````
Then to set a servo attached to pin 11 to the middle of its range run this command:
````bash
$ node center 11
````
Once your servo is centered you can align it for mounting. 

![Centering servo ranges](https://raw.githubusercontent.com/dtex/tharp/master/assets/rangeExample.png)

In the example on the left the servo has been installed with 90° (center on a 180° servo) at a right angle to the robot. This leaves some of the servo's range unusable and other areas unreachable. In the example on the right however the servo is centered in the ideal range which gives us more freedom of movement.

Previous: [Get Oriented](Coordinate-Spaces) - Next: [Set Your Servo Ranges](Set-Your-Servo-Ranges)