This is a list of all the components that are included with Platypus and available for you to add to the entities in your game. If none of these suit your needs, design your own using [game/components/ec-template.js](https://github.com/PBS-KIDS/Platypus/tree/master/game/components/ec-template.js). If your new component is re-usable and you want to share it with others, add it to [engine/components/](https://github.com/PBS-KIDS/Platypus/tree/master/engine/components/) and make a pull request!

## Handlers
These components listen for the game engine `tick` event and trigger events corresponding to their role.

* [[Handler-AI]]
* [[Handler-Controller]]
* [[Handler-Logic]]
* [[Handler-Render-Createjs]]
* [[Handler-Render-Dom]]

## AI Components
These components listen for a `handle-ai` event every tick. 

* [[ai-chaser]]
* [[ai-pacer]]

## Controller Components
These components listen for a `handle-controller` event every tick. Currently there is a single strictly controller component. However, some render components can trigger messages on the entity, so they are listed here as well.

* [[Dom-Element]]
* [[Entity-Controller]]
* [[Render-Animation]]
* [[Render-Debug]]
* [[Render-Image]]

## Logic Components
These components listen for a `handle-logic` event every tick. 

* [[logic-angular-movement]]
* [[logic-button]]
* [[logic-carrier]]
* [[logic-delay-message]]
* [[logic-destroy-me]]
* [[logic-directional-movement]]
* [[logic-fps-counter]]
* [[logic-gravity]]
* [[logic-impact-launch]]
* [[logic-jump]]
* [[logic-pacing-platform]]
* [[logic-portable]]
* [[logic-portal]]
* [[logic-pushable]]
* [[logic-rebounder]]
* [[logic-region-spawner]]
* [[logic-rotational-movement]]
* [[logic-shield]]
* [[logic-spawner]]
* [[logic-state-machine]]
* [[logic-switch]]
* [[logic-teleportee]]
* [[logic-teleporter]]
* [[logic-timer]]
* [[logic-wind-up-racer]]

## Collision Components
* [[collision-basic]]
* [[collision-filter]]
* [[collision-group]]
* [[collision-tiles]]
* [[handler-collision]]

## Render Components
These components listen for a `handle-render` event every tick or rely on components that do. 

* [[audio]]
* [[dom-element]]
* [[render-animation]]
* [[render-debug]]
* [[render-destroy-me]]
* [[render-image]]
* [[render-tiles]]
* [[voice-over]]

## Loader Components
* [[asset-loader]]
* [[level-scrambler]]
* [[tiled-loader]]
* [[xhr]]

## Entity-to-entity Communication
* [[broadcast-events]]
* [[entity-linker]]

## Map-based Movement
* [[node-map]]
* [[node-resident]]

## Other Components
* [[camera]]
* [[camera-follow-me]]
* [[change-scene]]
* [[component-switcher]]
* [[counter]]
* [[enable-ios-audio]]
* [[entity-container]]
* [[random-events]]
