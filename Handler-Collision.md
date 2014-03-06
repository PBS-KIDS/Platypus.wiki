# COMPONENT **handler-collision**
This component checks for collisions between entities which typically have either a [[Collision-Tiles]] component for tile maps or a [[Collision-Basic]] component for other entities. It uses `entity-container` component messages if triggered to add to its collision list and also listens for explicit add/remove messages (useful in the absence of an `entity-container` component).

## Dependencies:
- [[handler-logic]] (on entity) - At the top-most layer, the logic handler triggers `check-collision-group` causing this component to test collisions on all children entities.

## Messages

### Listens for:
- **child-entity-added, add-collision-entity** - On receiving this message, the component checks the entity to determine whether it listens for collision messages. If so, the entity is added to the collision group.
  - @param message ([[Entity]] object) - The entity to be added.
- **child-entity-removed, remove-collision-entity** - On receiving this message, the component looks for the entity in its collision group and removes it.
  - @param message ([[Entity]] object) - The entity to be removed.
- **check-collision-group** - This message causes the component to go through the entities and check for collisions.
  - @param message.camera (object) - Optional. Specifies a region in which to check for collisions. Expects the camera object to contain the following properties: top, left, width, height, and buffer.

### Child Broadcasts
- **prepare-for-collision** - This message is triggered on collision entities to make sure their axis-aligned bounding box is prepared for collision testing.
- **relocate-entity** - This message is triggered on an entity that has been repositioned due to a solid collision.
- **hit-by-[collision-types specified in collision entities' definitions]** - When an entity collides with an entity of a listed collision-type, this message is triggered on the entity.
  - @param message.entity ([[Entity]]) - The entity with which the collision occurred.
  - @param message.type (string) - The collision type of the other entity.
  - @param message.shape ([[CollisionShape]]) - This is the shape of the other entity that caused the collision.
  - @param message.x (number) - Returns -1, 0, or 1 indicating on which side of this entity the collision occurred: left, neither, or right respectively.
  - @param message.y (number) - Returns -1, 0, or 1 indicating on which side of this entity the collision occurred: top, neither, or bottom respectively.

## Methods
- **getWorldEntities** - This method returns an object containing world entities grouped by collision type.
  - @return entities (object) - a list of key/value pairs where the keys are collision types and the values are arrays of entities of that type.
- **getWorldTerrain** - This method returns an entity representing the collision map of the world.
  - @return entity ([[Entity]]) - An entity describing the collision map of the world.
- **getEntityCollisions** - This method returns a list of collision objects describing soft collisions between an entity and a list of other entities.
  - @param entity ([[Entity]]) - Required: The entity to test against the world.
  - @param entities (Array of [[Entity]]) - Optional: The list of entities to check against. By default this is all the entities in the world.
  - @return collisions (Array of Objects) - This is a list of collision objects describing the soft collisions.

## JSON Definition:
    {
      "type": "handler-collision"
      // This component has no customizable properties.
    }