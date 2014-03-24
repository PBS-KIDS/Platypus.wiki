# COMPONENT **render-tiles**
This component handles rendering tile map backgrounds. When rendering the background, this component figures out what tiles are being displayed and caches them so they are rendered as one image rather than individually. As the camera moves, the cache is updated by blitting the relevant part of the old cached image into the new cached image and then rendering the tiles that have shifted into the camera's view into the cache. For most use-cases, [[Tiled-Loader]] will handle this component's options and editing its definition properties should be unnecessary.

## Dependencies:
- [createjs.EaselJS][link1] - This component requires the EaselJS library to be included for canvas functionality.
- [[handler-render-createjs]] (on entity's parent) - This component listens for a render "handle-render-load" message to setup and display the content. This component is removed from the Handler-Render-Createjs list after the first tick because it doesn't possess a handle-render function. Instead it uses the camera-update function to update itself.

## Messages

### Listens for:
- **add-tiles** - This event adds a layer of tiles to render on top of the existing layer of rendered tiles.
  - @param message.imageMap (2d array) - Required. This lists a mapping of tile indexes to be rendered.
- **camera-loaded** - Provides the width and height of the world.
- **camera-update** - Triggered when the camera moves, this function updates which tiles need to be rendered and caches the image.
  - @param camera (object) - Required. Provides information about the camera.
- **handle-render-load** - This event is triggered before `handle-render` and provides the CreateJS stage that this component will require to display. In this case it compiles the array of tiles that make up the map and adds the tilesToRender displayObject to the stage.
  - @param message.stage ([createjs.Stage][link2]) - Required. Provides the render component with the CreateJS drawing [Stage][link2].
- **peer-entity-added** - If this component should cache entities, it checks peers for a "renderCache" display object and adds the display object to its list of objects to render on top of the tile set.
  - @param entity ([[Entity]]) - This is the peer entity to be checked for a renderCache.

## JSON Definition
    {
      "type": "render-tiles",
      
      "spritesheet": {
      //Required. Defines an EaselJS sprite sheet to use for rendering the tiles. See http://www.createjs.com/Docs/EaselJS/SpriteSheet.html for the full specification.

	      "images": ["example0", "example1"],
	      //Required: An array of ids of the images from the asset list in config.js.
	      
	      "frames": {
	      //Required: The dimensions of the tiles on the image and how to offset them around the tile position. The image is automatically cut up into pieces based on the dimensions. 
                "width":  32,
                "height": 32,
                "regY":   0,
                "regX":   0
	      },
	      
	      "animations":{
	      //Required: The list of tiles.
			"tile-0": 0,
			"tile-1": 1,
			"tile-2": 2,
			"tile-3": 3
		  }
      },
      
      "imageMap" : [["tile-0","tile-0","tile-0","tile-0","tile-3"],["tile-2","tile-1","tile-2","tile-3","tile-3"]],
      //Required - This is a two dimensional array of the spritesheet indexes that describe the map that you're rendering.
	  
	  "scaleX" : 1,
	  //Optional - The x-scale the tilemap is being displayed at. Defaults to 1.
	  
	  "scaleY"  : 1,
	  //Optional - The y-scale the tilemap is being displayed at. Defaults to 1.
	  
	  "tileWidth"  : 32,
	  //Optional - The the width in pixels of a tile. Defaults to 10.
	  
	  "tileHeight"  : 32,
	  //Optional - The the height in pixels of a tile. Defaults to 10.
	  
	  "buffer"  : 32,
	  //Optional - The amount of space in pixels around the edge of the camera that we include in the buffered image. Is multiplied by the scaleX to get the actual buffersize. Defaults to the tileWidth.
	  
	  "entityCache": false
	  //Optional - Whether to cache entities on this layer if the entity's render component requests caching. Defaults to `false`.
    }
    
[link1]: http://www.createjs.com/Docs/EaselJS/module_EaselJS.html
[link2]: http://createjs.com/Docs/EaselJS/Stage.html