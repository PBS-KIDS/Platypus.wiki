Layers are a set of entities with certain characteristics that form part of the structure of the engine.  They are meant to provide both logical and visual separation between parts of the game. 

#Setup
To create a layer, we create a JSON file and add it to the 'entities' folder of the configuration with the filename that we want to refer to it by in the code. Once that is in place, we can start editing the layer JSON definition. Here we add all the components that we want to make up the layer. Layers typically contain an [EntityContainer](http://platypus.gopherwoodstudios.com/classes/platypus.components.EntityContainer.html) and various handlers like [HandlerLogic](http://platypus.gopherwoodstudios.com/classes/platypus.components.HandlerLogic.html) and [HandlerRender](http://platypus.gopherwoodstudios.com/classes/platypus.components.HandlerRender.html). It may look something like this:

    {
        "id": "action-layer",
        "components": [
            {"type": "HandlerLogic"},
            {"type": "HandlerCollision"},
            {
               "type": "Camera",
               "width": 3200 
            },
            {"type": "HandlerRender"},
            {"type": "HandlerController"},
            {"type": "EntityContainer", 
                "entities": [{"type": "collectible-manager"}]
            },
            {"type": "TiledLoader"}
        ]
    }

The layer automatically sends a tick to all of its components when it receives it from the [Scene](http://platypus.gopherwoodstudios.com/classes/platypus.Scene.html).