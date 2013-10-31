The Platypus engine has several build scripts for testing and deploying games, described below.

### Build Process

The build scripts are located in the /tools/ folder. When invoked, they perform various actions and post the resulting game builds to the folders specified in config.js. The default folders are /game/ and /debug/. 

There are many scripts in the folder that the build tools use, the scripts that you need to know about are fast-compile, full-compile and refresh-images. There are two versions of each, a .bat file for Windows users and a .sh version for *nix users.

Example *nix terminal use: bash full-compile.sh


### Fast Compile

Fast compile is used when making iterative changes to game code or Tiled level designs. It skips the image manipulation processes to allow quicker builds.

### Full Compile

Full compile uses all build processes and should be used when making changes to assets and source, or when you are ready to test a final version of your game or deploy.

### Refresh Images

This is used when making changes to image assets only and allows artists to view changes quickly. This does not update Tiled map changes.