# COMPONENT **handler-logic**
A component that handles updating logic components. Each tick it calls all the entities that accept 'handle-logic' messages.

## Dependencies
- **Needs a 'tick' call** - This component doesn't need a specific component, but it does require a 'tick' call to function. It's usually used as a component of an "action-layer".

## Messages

### Listens for:
- **child-entity-added** - Called when a new entity has been added and should be considered for addition to the handler. If the entity has a 'handle-logic' message id it's added to the list of entities. 
  - @param entity (Object) - The entity that is being considered for addition to the handler.
- **tick** - Sends a 'handle-logic' message to all the entities the component is handling. If an entity does not handle the message, it's removed it from the entity list.
  - @param resp (object) - An object containing delta which is the time passed since the last tick. 
- **pause-logic** - `handle-logic` messages cease to be triggered on each tick
  - @param resp.time (number) - If set, this will pause the logic for this number of milliseconds. If not set, logic is paused until an `unpause-logic` message is triggered. 
- **unpause-logic** - `handle-logic` messages begin firing each tick.
- **camera-update** - Changes the active logic area when the camera location changes.
  - @param resp.viewportLeft (number) - The left side of the camera viewport in world units. 
  - @param resp.viewportTop (number) - The top side of the camera viewport in world units. 
  - @param resp.viewportWidth (number) - The width of the camera viewport in world units. 
  - @param resp.viewportHeight (number) - The height of the camera viewport in world units. 

### Child Broadcasts:
- **handle-logic** - Sent to entities to run their logic.
  - @param object - An object containing a delta variable that is the time that's passed since the last tick.
- **handle-post-collision-logic** - Sent to entities to run logic that may depend upon collision responses.
  - @param object - An object containing a delta variable that is the time that's passed since the last tick.
- **logical-state** - Sent to entities when their logical state has been changed.
  - @param object - An object a list of key/value pairs representing the owner's state (this value equals owner.state).

## JSON Definition
    {
      "type": "handler-logic",
      
      "buffer" : 12,		//The buffer area around the camera in which entity logic is active. This value changes the buffer in all directions. Defaults to the camera width / 10.
      "bufferWidth" : 12, 	//The buffer area around the camera in which entity logic is active. This value changes the buffer in width only and overrides the buffer value. Defaults to the camera width / 10.
      "bufferHeight" : 12, 	//The buffer area around the camera in which entity logic is active. This value changes the buffer in height only and overrides the buffer value. Defaults to the camera width / 10.
      "bufferLeft" : 12,	//The buffer area around the camera in which entity logic is active. This value changes the buffer at the left of the camera and overrides buffer and bufferWidth. Defaults to the camera width / 10.
      "bufferRight" : 12,	//The buffer area around the camera in which entity logic is active. This value changes the buffer at the right of the camera and overrides buffer and bufferWidth. Defaults to the camera width / 10.
      "bufferTop" : 12,		//The buffer area around the camera in which entity logic is active. This value changes the buffer at the top of the camera and overrides buffer and bufferHeight. Defaults to the camera width / 10.
      "bufferBottom" : 12	//The buffer area around the camera in which entity logic is active. This value changes the buffer at the bottom of the camera and overrides buffer and bufferHeight. Defaults to the camera width / 10.
    }