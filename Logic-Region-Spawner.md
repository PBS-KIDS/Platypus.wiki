# COMPONENT **logic-region-spawner**
This component spawns new entities within a given area at set intervals.

## Dependencies
- [[handler-logic]] (on entity's parent) - This component listens for a logic tick message to determine whether to spawn another entity.

## Messages

### Listens for:
- **handle-logic** - On a `tick` logic message, the component determines whether to spawn another entity.
  - @param message.deltaT - To determine whether to spawn, the component keeps a running count of tick lengths.

## JSON Definition
    {
      "type": "logic-spawner",
      // List all additional parameters and their possible values here.
      
      "spawn": "teddy-bear",
      // Required. String identifying the type of entity to spawn.
      
      "interval": 30000,
      // Optional. Time in milliseconds between spawning an entity. Defaults to 1000.
      
      "regions": {
      // If spawning entity covers a large area, the spawned entities can be randomly spawned over a regional grid, so that the whole area gets a somewhat uniform coverage of spawned entities

        "width": 4000,
        "height": 5000,
        // Optional. Dimensions of a spawning region in world units. Defaults to entity's dimensions. The entity's dimensions are sliced into chunks of this size for spawn distribution.
      }
    }