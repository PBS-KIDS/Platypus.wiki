The Platypus configuration is the central configuration file in the engine. If you start with the Platypus template as described in [[Build-Instructions]], it can be found in "src/config/platypus" and contains global game settings and a list of all the files that will be included in the game. Its structure takes the following form:
      {
          "platypus": {
              "global": {}, // Global Platypus settings go here.
              "assets": [], // Images and preloaded sounds should be listed here if they should be loaded graphically.
              "entities": {},
              "levels": {},
              "scenes": {},
              "spriteSheets": {}
          },
          "sounds": {} // Platypus uses the SpringRoll audio system and syntax for audio assets.
      }

##Global
The `global` section specifies settings that determine behavior for the [Game](http://platypus.gopherwoodstudios.com/classes/platypus.Game.html) object.

##Assets
The `assets` section lists art and audio assets and properties that define those assets. In their most simplified form, the listing may look something like this: `"assets": ["powerup.png", "bonus.png"]`

##Entities
This section lists the JSON entity definitions used in the game.

##Scenes
This section lists the scenes used in the game.

##Levels
The levels that make up the game. These should be JSON exports from the Tiled Map Editor.
