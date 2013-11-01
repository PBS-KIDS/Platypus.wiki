# COMPONENT **logic-shield**
This component creates an entity and connects it with the current entity. This is useful for entities that have a one-to-one relationship with a given entity and must move as if connected to the host entity.

## Dependencies:
- [[handler-logic]] (on entity's parent) - This component listens for a logic tick message to maintain and update its location.

## Messages

### Listens for:
- **handle-logic** - On a `tick` logic message, the component updates its location according to its current state.
- **wield-shield, [equivalent message]** - creates and connects the shield entity to this entity.
  - @param message.pressed (boolean) - Optional. If `message` is included, the component checks the value of `pressed`: false causes a "drop-shield" behavior.
- **drop-shield, [equivalent message]** - Removes shield entity from this entity and destroys it.

## JSON Definition
    {
      "type": "logic-shield",

      "shield": "cardboard-box",
      // Required: string identifying the type of entity to create as a shield.
      
      "state": "covered",
      // Optional. The entity state that should be true while shield is in place. Defaults to "shielded".
      
      "offsetX": 45,
      "offsetY": -20,
      // Optional. Location relative to the entity where the shield should be located once created. Defaults to (0, 0).
      
      "message": "found-box",
      // Optional. Alternative message triggered on entity that should trigger "wield-shield" behavior.
      
      "stopMessage": "got-wet"
      // Optional. Alternative message triggered on entity that should trigger "drop-shield" behavior.
    }