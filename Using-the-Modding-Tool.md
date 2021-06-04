# Materials Needed
**Before you use the modding tool you're going to need a few things**
* An OGG file of the song you want to use
* A JSON file with the MIDI data that the tool will use to generate the chart
* 3 X 2 sprite sheets of the animations you'll be using in your mod

**Optional materials**
* An OGG file with a sound for when you get a `Game Over` screen
* A 256x256 image to act as the pattern for the background

***
         
      Note : Static background support is planned for a later version of the modding tool.

# Tool Overview
![tool_main](https://user-images.githubusercontent.com/42328288/120863722-01ecf600-c559-11eb-8813-22b65f35ebbd.png)

### Charter
* `Load Song` : OGG file of the song you wish to use
* `Load JSON` : MIDI data converted to JSON ( Not Required to generate chart )
* `Load Pattern` : 256x256 image to act as the pattern for the background ( Optional )
* `Load JSON` : MIDI data converted to JSON ( Optional )
* `Post Song Delay` : Amount of time to wait before ending the level after the chart ends.
* `Generate Chart` : Will create a `Chart.cfg` with all of your `Transition Objects` and MIDI data; Will also copy all files loaded in the charter section to the mod files.

### Transition Generator
* `Sprite Sheet` : The sprite sheet for the animation to play at the specified beat.
* `FX Sheet` : The sprite sheet for the `FX` layer, that will play a single time on a transition.
* `Hit Sound` : The `OGG` sound that plays when you hit a note during the level.
* `Transition Sound` :  The `OGG` sound that that will play a single time on a transition.
* `Loop / Don't loop Without Input` :  A toggle that will determine if your animation will loop **even if no notes are pressed**
* `Music Volume` : Music volume for the level.
* `SFX Volume` : Sound FX volume  for the level.
* `Animation Speed` : This is the value that determines how fast a singe animation loop will be. Use this is to fine tune you animation when you `preview` it.
* `Flash Screen` : A toggle that will determine if the screen flashes during a transition
* Add Transition` : Will create a `Transition Object` with all of your transition data; Will also copy all files loaded in the transition section to the mod files.

### Preview
* `Play / Pause` : Plays / Pauses the loaded sprite sheet with music (Requires Song `OGG` and Chart `JSON` to be loaded)
* `Stop / Reset` : Stops the animation and music; Will set `current beat` back to `0`
* `Go To Beat` : Will seek the song to the specified beat; Will also set the `current beat` to that number.
     
      Warning: Functions may be added or removed in later versions of this tool

Now that you know what all the buttons do. Let's get started >:3

# Process
Here are the steps for using the modding tool

### Step 1 : Name your mod

When you open the tool, you'll be prompted to give it a name. 
Once you type in the name of the tool and hit `Create`, It will
create a folder in the directory specified below the create button
that will contain all of the folders necessary to place you loaded files.

**For Example:**<br />
![splash_screen](https://user-images.githubusercontent.com/42328288/120863056-f1884b80-c557-11eb-8087-a7e0d78f3da4.png)

**Will create:**<br />
![folder_created](https://user-images.githubusercontent.com/42328288/120863054-f1884b80-c557-11eb-82fb-2350c9f2fb16.png)

**Conatining:**<br />
![interior](https://user-images.githubusercontent.com/42328288/120863189-23011700-c558-11eb-8838-fa773ea8a8d0.png)

### Step 2 : Load 

The file should be of type `OGG`; Click on `Load Song` and select you file from the popup

### Step 3 : Load your JSON data

     Warning : The tool currently only charts data stored on MIDI track [2]. This will be changed in later updates

If you have a MIDI file already, you can convert it to JSON by dropping it into [Visipiano's MIDI to JSON converter](https://www.visipiano.com/midi-to-json-converter/)

The file should be of type `JSON`; Click on `Load JSON` and select you file from the popup

### Step 4 : Load your sprite sheets




During official development I used [Clip Studio Paint](https://www.clipstudio.net/en/?gclid=Cj0KCQjwnueFBhChARIsAPu3YkR62TFsLJamLcFkSoKHFmrQTqqy-i6ihtr4Xyi8iWi5Ym7cjXVRNroaAg--EALw_wcB), but any program that can export `PNG` images or export a `PNG` image sequence will work.

More info on how to make sprite sheets [Here](#ss).



 