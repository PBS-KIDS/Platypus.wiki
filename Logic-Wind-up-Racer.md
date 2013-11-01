# COMPONENT **logic-wind-up-racer**
Replicates logic for a wind-up toy: listens for a wind-up message over a series of ticks to charge, and then begins racing once the charge is complete.

## Dependencies:
- [[handler-logic]] (on entity's parent) - This component listens for a logic tick message to maintain and update its location.

## Messages

### Listens for:
- **handle-logic** - On a `tick` logic message, the component updates its charging counter if necessary.
  - @param message.deltaT - To determine how much to charge, the component checks the length of the tick.
- **wind-up, [equivalent message]** - creates and connects the shield entity to this entity.
  - @param message.pressed (boolean) - Optional. If `message` is included, the component checks the value of `pressed`: false causes a "drop-shield" behavior.
- **stop-racing** - stops the entity movement.
- **hit-solid** - On receiving this message, the entity stops racing.
  - @param collisionInfo.x (number) - Either 1,0, or -1. 1 if we're colliding with an object on our right. -1 if on our left. 0 if not at all. 

### Local Broadcasts:
- **winding** - This message is triggered when the entity begins winding up.
- **stopped-winding** - This message is triggered when the entity stops winding.
- **racing** - This message is triggered when winding is finished and the entity begins racing.
- **stopped-racing** - This message is triggered when the entity stops racing.
- **blocked** - This message is triggered if the entity collides while racing.
  - @param message (object) - Collision information from the "hit-solid" message. 

## JSON Definition
    {
      "type": "logic-wind-up-racer",

      "windTime": 1000,
      // Optional. Time in milliseconds that entity needs to receive wind-up calls before racing can begin. Defaults to 500.
      
      "raceTime": 4000,
      // Optional. Time in milliseconds that entity will race before coming to a stop. Defaults to 5000.
      
      "speed": 1,
      // Optional. Velocity at which the entity should travel while racing. Defaults to 0.3.
      
      "message": "do-action"
      // Optional: If specified, this message will cause the entity to wind up on this message in addition to "wind-up".
    }