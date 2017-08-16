To create an [Entity](http://platypus.gopherwoodstudios.com/classes/platypus.Entity.html), we create a JSON file and add it to the "src/config/platypus/entities" folder. Once we have this in place we can start editing the entity JSON file. Here we add the components that we want to make up the entity. Here is an example of an entity JSON file with two component definitions:

    {
        "id": "pickaxe",
        "components": [{
            "type": "CollisionBasic", 
            "collisionType": "pickaxe"
        },{
            "type": "LogicDestroyMe"
        }]
    }

The **types** are the ids of the components from the Platypus configuration. The other fields are passed in as the **definition** into the constructor of the components.