There are a few steps to properly configuring you servos:
* Find the servos' lower limits
* Find the servos' upper limits
* Make sure that the servo is moving in the right direction
* Align the servo in the global coordinate space

### range.js
````javascript
var five = require("johnny-five");
var board = new five.Board();

board.on("ready", function() {
  var servo = new five.Servo(process.argv[2]);
  
});
````

Previous: [Assemble Your Robot](Assemble-Your-Robot) - Next: [???](???)