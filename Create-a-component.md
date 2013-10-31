A group of components make up an [[Entity]]'s functionality. Each [[Component]] serves a particular role for the entity. Together they make up the sum functionality of an entity by executing code when they receive messages and by sending messages of their own. 

To begin we create a copy of the 'src/js/example-components/ec-template.js' and name it what we want to name our new component. This file is a template for creating a component and includes comments to guide us through the process of creating a component.

Once we've named our component we need to add it to the config.json file. We do that by adding it to the 'components' section of the config file and giving it an id. This is the id we'll use in our [[Entity]] definitions to indication which components we want.

Here's an example from the config.json file: 

	"components": [ 
		{"id": "enable-ios-audio",           "src": "../js/standard-components/enable-ios-audio.js"},
		{"id": "handler-controller",         "src": "../js/standard-components/handler-controller.js"},
		{"id": "tiled-loader",               "src": "../js/standard-components/tiled-loader.js"}
	]

Once we've added it to the config file you can start editing the JavaScript file. 

Here's a short list of the things you'll want to do to get started:
* Change the name of the component to match the id you gave it in the config file.
* Each time you add a function that requires a message from outside the component, add that message id to the array in the addListeners() function call in the constructor. This will make sure you receive those messages
* Make sure to remove any references to objects in the destroy function.
* The **addListeners**, **removeListeners**, and **addListener** functions are common to all components and should not need any editing unless you're making significant changes to the core engine.
