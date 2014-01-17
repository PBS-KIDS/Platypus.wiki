# CLASS game
This class is used to create the `platformer.game` object. The `game` object handles loading [[Scene]]s and transitions between scenes. It also accepts external events and passes them on to the current scene.

## Methods
- **constructor** - Creates an object from the game class.
  - @param definition (object) - Collection of settings from config.json.
  - @param onFinishedLoading (function) - An optional function to run once the game has begun.
- **tick** - Called by the CreateJS ticker. This calls tick on the scene.
  - @param delta (number) - The time passed since the last tick.
- **loadScene** - Loads a scene. If there's a transition, performs the transition.
  - @param sceneId (string) - The scene to load.
  - @param transition (string) - What type of transition to make. Currently there are: 'fade-to-black' and 'instant'
- **loadNextScene** - Sets the currentScene to the specified scene. Called by loadScene, shouldn't be called on its own.
  - @param sceneId (string) - The scene to load.
- **completeSceneTransition** - Ends the transition and destroys the old scene. Called when the scene effect is finished.
- **addEventListener** - Adding event listeners to the specified element and assigning callback functions.
  - @param element (DOM element) - The element to add the eventListener to.
  - @param event (DOM events) - The event to listen for.
  - @param callback (function) - The function to call when the event occurs.
- **destroy** - Destroys the object so that it's ready to garbage collect.
- **getEntitiesByType** - This method will return all game entities that match the provided type. For console debugging, you can also reference this function directly.
  - @param type (string) - Required. The entity type to find.
  - @return entities (Array of [[Entity]] objects) - Returns the entities that match the specified entity type.
- **getEntityById** - This method will return the first entity it finds with a matching id. For console debugging, you can also reference this function directly.
  - @param id (string) - Required. The entity id to find.
  - @return entity ([[Entity]] object) - Returns the entity that matches the specified entity id.

## Helper Function
- **bindEvent** - Returns a function which takes in an event and calls the callback function passing it the eventId and the event.
  - @param eventId (string) - The id of the event we're binding to.
  - @param callback (function) - The function to call.