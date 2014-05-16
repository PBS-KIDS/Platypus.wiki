Mobile devices have a variety of limitations that make creating audio tracks for them a special challenge, so we thought it would be useful to describe our solution to the problems we have faced.  The design below is primarily for the Android browser and iOS Safari.

##Many mobile devices will only play a single track at a time
This is not something you can solve so much as deal with. For devices that use a single track, you will be forced to choose what audio is most important and design the game so it can function without the other sounds. This usually means deciding between background music and sound effect tracks. If your game requires both to play, it's not going to work on current mobile devices.

##Sounds do not always start or end on time
Most mobile devices will not start and/or end sounds with precise timing. This means creating games that require sound effects that are consistent and well-timed is extremely difficult and probably not worth it. The imprecision in timing also factors into how you create the sound files for mobile devices (explained below).

##iOS devices require user input to initiate an audio track
This means that every sound you want to play must be initialized by the user, which is...unreasonable. To solve this problem, we allow you to put all of the sounds in the game into a single track which is started once at the beginning of the game and kept active for the rest of the game. Our engine allows the developer to jump to parts of the track, play them, and then automatically pauses the sound until it needs to play another piece.

When assembling the audio track, developers should insert 2 seconds of silence at the beginning of the track and ~1 second of silence between each sound. These gaps help prevent misplays that occur with slower devices and audio cutting off at the wrong moment.

In the config file the tracks are set up as follows:

    {
        "id": "powerup",
        "src": {
            "ogg": "../audio/powerup.ogg",
            "mp3": "../audio/powerup.mp3",
            "m4aCombined": {
                "assetId": "combined", 
                "src": "../audio/combined.m4a",
                "data": {"offset": 5000, "length": 370}
            }
        }
    }

In this example we have two normal audio files for desktop devices and the m4aCombined file used for mobile devices. With the combined file we provide an **assetId** and **src** for the audio file. These should be the same for all the mobile sounds we want to play. We also have a **data** field where we set the **offset** and **length**. The **offset** is where the audio is located in the file in milliseconds from the beginning of the track. The **length** is how much we want to play past the offset in milliseconds. We recommend setting the offset ~1/4 of a second before the audio you want to play and playing ~3/4 of a second past the end of the audio sprite for the best performance. 

Once this definition is created, the audio can be referred to in code by the **id** (in this case 'power-up') in all versions of the game with the engine handling how the audio is played.

There are some automated tools available for assembling audio sprites, though the JSON output would need to be edited to match the above example. One such tool is [AudioSprite](https://github.com/tonistiigi/audiosprite)

##iOS devices are persnickety about the types of audio they will play
We've had some difficulties getting audio file types playing on iOS devices despite the fact that they are supported by the Safari browser. The only audio file type we've been able to run on iOS safari is m4a created/converted in iTunes **on an Apple device**. That last bit is important, creating the same file in iTunes on a Windows machine produced an audio file that wouldn't  play in iOS Safari.

##Playing audio causes hitches in frame rate in some mobile devices
While we have not investigated this thoroughly, it seems that playing a sound, even starting from a paused state, can cause a hitch in the frame rate. To solve this we recommend either not playing sounds or playing background music rather than sound effects on mobile devices.