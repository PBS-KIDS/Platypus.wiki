The platformer engine uses a component-based structure for entities.This means an entity's functionality is determined by the pieces (called components) that make it up. These components are designed to be self-contained and reusable in multiple types of entities. Thus components, for the sake of re-usability, do not directly call functions in other components. Instead, components use a loosely-coupled messaging system to handle communication between components in a single entity and between components across entities. 

#Listening for a Message
The messaging system is built into an entity, such that whenever an entity receives a message (ie. a message is triggered on an entity), the message is handled by all of the entity's components that are listening for that message. An entity knows which components are listening for which messages because the components themselves bind appropriate handlers to the messages. Which messages a component binds to is set in the constructor like this:

    this.addListeners(['handle-logic', 'set-velocity', 'teleport']);

The strings in the array are the ids of the message that this component will respond to. If you add new functions to a component that will be called by a message, you'll need to add the message name to this list.

#Sending a Message

To communicate with another component on an entity, a component sends a message to its owner entity. The entity will then pass it onto the listening component.

The function that does this is trigger() (found in [[Entity]]). The call would look something like this: 

    this.owner.trigger('message-name', messageData, false);

'message-name' is the message id that the other component is listening for. 'messageData' is the content of the message. This can be a value or an object. The third parameter turns the message tracking on or off for this message. The message tracking will log the message contents to the JavaScript console. You can also turn message debugging on when you send messageData that is an object with a 'debug: true' key/value pair.

##Messages Between Entities
To send a message between two entities, there are a few methods we use. If you are creating a component and have a reference to the entity that you need to talk to you can simply do:

    entity.trigger('message-name', messageData);

Thus calling the message on only that entity.

If you don't have a reference to the entity you need to send a message to or are building out an entity using components, there are two components that can be used to manage messages: [[Broadcast-Events]] and [[Entity-Container]].

###Broadcast-Events

[[Broadcast-Events]] takes a received message and broadcasts it to different portions of the game. It can broadcast it game-wide, to the parent of the current entity, and to its own entity (useful when you need to remap the message id). Game-wide broadcasts are sent to the scene which broadcasts them to the current layer entities, which sends them to all their components. The parent broadcasts go to the parent of the entity, which in most (but not all) cases is the layer. Entity broadcasts are sent to the entity that the [[Broadcast-Events]] component is on.

Setting up the [[Broadcast-Events]] component looks something like this. The `events`, `parentEvents`, and `renameEvents` are the game-wide, parent, and entity broadcast event definitions. The first field is the message the [[Broadcast-Events]] component is listening for, the second field is the message it will send. The message data that the triggering message contains will be transferred to the new message.

    {
	"type": "broadcast-events",
	"events": {"broadcast-gem-collected": "gui-gem-collected"},
	"parentEvents": {"broadcast-gem-collected": "gui-gem-collected"},
	"renameEvents": {"broadcast-gem-collected": "gui-gem-collected"}
    }

###Entity-Container

[[Entity-Container]] is a component that is used to hold references to children entities. It is frequently used in layers to hold all the entities on a layer.

The entity container sends several messages when entities are added or removed from it. These messages are: 'child-entity-added', 'peer-entity-added', 'child-entity-removed', and 'peer-entity-removed'. The 'child' messages are sent to the owner of the container, while the 'peer' messages are sent to all the other entities in the container. These messages include a reference to the entity added and are useful when you need a reference to one of the objects in the container. 

The [[Entity-Container]] can also rebroadcast messages it receives to all of it's children. This is done by defining a list of `childEvents` like this: 

	{"type": "entity-container", 
	    "entities": [
	        {"type": "an-entity"}
	    ],
	    "childEvents": ['rebroadcast-me']
	}

In this case, the [[Entity-Container]] has one object in it 'an-entity' and one child event 'rebroadcast-me'. Now, when the entity container receives a 'rebroadcast-me' message it will send it to all the entities it contains.

##Connecting The Pieces
So, to send a message from one entity to another, you could add a [[Broadcast-Events]] component to the entity sending the message and use its game-wide broadcast feature to send a message to the [[Scene]] which would then pass the message to its layers. In the layer you add the message id of your message to the [[Entity-Container]] definition so that the message will be sent to all the entities contained inside. In this way, the entity listening for a given message will receive it.