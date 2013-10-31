# COMPONENT **destroy-me**
This component will cause the entity to remove itself from its parent upon receiving a given message.

## Dependencies:
- [[Entity-Container]] (on entity's parent) - This component requires the entity to have `entity.parent` defined as the entity containing this entity. This is commonly provided by an [[Entity-Container]] on the parent entity.

## Messages

### Listens for:
- **destroy-me** - On receiving this message, the component removes this entity from the parent, which typically destroys the entity.
- **[Message specified in definition]** - An alternative message can be specified in the JSON definition that will also cause the entity's removal.

## JSON Definition:
    {
      "type": "destroy-me",
      
      "message": "hit-by-wrench",
      // Optional: If specified, this message will cause the entity to be removed in addition to a "destroy-me" message.
      
      "delay": 250
      // Optional: Time in milliseconds before entity should be destroyed. If not defined, it is instantaneous.
    }
