There is a good chance that you will want to limit the range of your servos to avoid having your chains (legs, arms, whatever) hit other parts of the robot. First we are going to set the range without regard to our global coordinate space. Here is a script that will help you find your ranges:

### range.js
````javascript
var five = require("johnny-five");
var board = new five.Board();

board.on("ready", function() {
  var servo = new five.Servo(process.argv[2]);
  
});
````

Previous: [Assemble Your Robot](Coordinate-Spaces) - Next: [Set Your Servo Ranges](Set-Your-Servo-Ranges)