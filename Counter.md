# COMPONENT **counter**
A simple component that keeps count of something and sends messages each time the count changes.

## Messages

### Listens for:
- **change-count** - Changes the count to the given value.
  > @param data.count (number) - The new count value.
- **[change-count message from definition]** - If the entity has multiple counters, you can define a message specific to each counter that will be translated into a change-count call within the object.
  > @param data.count (number) - The new count value.

### Local Broadcasts:
- **refresh-count** - A call used to notify other components that the count has changed.
  > @param number - The count.
  
## JSON Definition
    {
      "type": "counter",
      "message" : "coin-change-count"
      //Optional - An alternate message to change-count. Used in the case that you have two counters on the same entity and want to talk to a specific one.
    }