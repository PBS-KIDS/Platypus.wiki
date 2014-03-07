# CLASS messenger
The Messenger object facilitates communication between components and other game objects. Messenger is currently used by [[Entity]] and [[entity-container]].

## Messages

### Local Broadcasts:
- **load** - The entity triggers `load` on itself once all the properties and components have been attached, notifying the components that all their peer components are ready for messages.

## Methods
- **[constructor]** - Returns a new Messenger object.
  - @return messenger - returns a newly instantiated messenger.
- **bind** - Used by components to bind handler functions to triggered events. 
  - @param event (string) - This is the message being listened for.
  - @param func (function) - This is the function that will be run when the message is triggered.
- **toString** - Returns a string describing the messenger.
  - @return string - Returns the type as a string of the form "[messenger object]".
- **trigger** - This method is used by both internal components and external entities to trigger messages. When triggered, messenger checks through bound handlers to run as appropriate.
  - @param event (variant) - This is the message(s) to process. This can be a string, an object containing an "event" property (and optionally a "message" property, overriding the value below), or an array of the same.
  - @param value (variant) - This is a message object or other value to pass along to event handler.
  - @param debug (boolean) - This flags whether to output message contents and subscriber information to the console during game development. A "value" object parameter (above) will also set this flag if value.debug is set to true.
  - @return integer - The number of handlers for the triggered message.
- **triggerEvent** - This method is used by both internal components and external entities to trigger messages on this entity. When triggered, entity checks through bound handlers to run as appropriate.
  - @param event (string) - This is the message to process.
  - @param value (variant) - This is a message object or other value to pass along to handlers.
  - @param debug (boolean) - This flags whether to output message contents and subscriber information to the console during game development. A "value" object parameter (above) will also set this flag if value.debug is set to true.
  - @return integer - The number of handlers for the triggered message.
- **unbind** - Used to unbind handler functions.
  - @param event (string) - This is the message the component is currently listening to.
  - @param func (function) - This is the function that was attached to the message.
- **getMessageIds** - This method returns all the messages that this entity is concerned about.
  - @return Array - An array of strings listing all the messages for which this messenger has handlers.