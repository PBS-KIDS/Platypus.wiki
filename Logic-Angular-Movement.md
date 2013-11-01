# COMPONENT **logic-angular-movement**
This component changes the (x, y) position of an object according to its current speed and heading. It maintains its own heading information independent of other components allowing it to be used simultaneously with other logic components like [[Logic-Pushable]] and [[Logic-Gravity]].

## Dependencies:
- [[handler-logic]] (on entity's parent) - This component listens for a logic tick message to maintain and update its location.

## Messages

### Listens for:
- **handle-logic** - On a `tick` logic message, the component updates its location according to its current state.
  - @param message.deltaT - To determine how far to move the entity, the component checks the length of the tick.
- **set-angle** - On receiving this message, the entity adjusts its movement orientation.
  - @param angle (number) - Number in radians to set the orientation of the entity.
- **stop** - Stops motion until a `move` message is received.
- **move** - Begins motion until a `stop` message is received.

## JSON Definition:
    {
      "type": "logic-angular-movement",
      
      "maxVelocity": 4.5,
      // Optional. Defines the distance in world units that the entity should be moved per millisecond. Defaults to 3.
      
      "acceleration": .04
      // Optional. Defines how quickly the entity should accelerate. Defaults to 0.01.
      
      "visualOrientationOffset": 1.57
      // Optional. Defines how much to rotate the image in addition to the movement rotation.
    }