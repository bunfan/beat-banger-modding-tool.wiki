# Materials Needed
**Before you use the modding tool you're going to need a few things**
* An OGG file of the song you want to use
* A JSON file with the MIDI data that the tool will use to generate the chart
* 3 X 2 sprite sheets of the animations you'll be using in your mod

**Optional materials**
* An OGG file with a sound for when you get a `Game Over` screen
* A 256x256 image to act as the pattern for the background
* Additional Sound FX

***
         
> **Note : Static background support is planned for a later version of the modding tool.**

# Tool Overview
![tool_main](https://user-images.githubusercontent.com/42328288/120863722-01ecf600-c559-11eb-8813-22b65f35ebbd.png)

### Charter
* `Load Song` : OGG file of the song you wish to use
* `Load JSON` : MIDI data converted to JSON ( Not Required to generate chart )
* `Load Pattern` : 256x256 image to act as the pattern for the background ( Optional )
* `Load OGG` : OGG file of the sound that plays when you get a `Game Over`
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
* `Add Transition` : Will create a `Transition Object` with all of your transition data; Will also copy all files loaded in the transition section to the mod files.

### Preview
* `Play / Pause` : Plays / Pauses the loaded sprite sheet with music (Requires Song `OGG` and Chart `JSON` to be loaded)
* `Stop / Reset` : Stops the animation and music; Will set `current beat` back to `0`
* `Go To Beat` : Will seek the song to the specified beat; Will also set the `current beat` to that number.
     
> **Warning: Functions may be added or removed in later versions of this tool**

Now that you know what all the buttons do. Let's get started >:3

# Process
Here are the steps for using the modding tool

## Step 1 : Name your mod.

When you open the tool, you'll be prompted to give it a name. 
Once you type in the name of the tool and hit `Create`, It will
create a folder in the directory specified below the create button
that will contain all of the folders necessary to place you loaded files.

**For Example:**<br />
![splash_screen](https://user-images.githubusercontent.com/42328288/120863056-f1884b80-c557-11eb-8087-a7e0d78f3da4.png)

**Will create:**<br />
![folder_created](https://user-images.githubusercontent.com/42328288/120863054-f1884b80-c557-11eb-82fb-2350c9f2fb16.png)

**Containing:**<br />
![interior](https://user-images.githubusercontent.com/42328288/120863189-23011700-c558-11eb-8838-fa773ea8a8d0.png)

## Step 2 : Load chart files.

Midi to chart correspondence:

| Midi Note   | Chart Note  |
| ----------- | ----------- |
| B           | No spawn    |
| C           | 1/2 Note    |
| C#          | 1/4 Note    |
| D           | 1/8 Note    |

* Click on `Load Song` and select your file from the popup
* Click on `Load JSON` and select your file from the popup

> If you have a MIDI file already, you can convert it to JSON by dropping it into [Visipiano's MIDI to JSON converter](https://www.visipiano.com/midi-to-json-converter/)

It should look something like this...<br />
![loaded_files](https://user-images.githubusercontent.com/42328288/120866606-50e95a00-c55e-11eb-98e8-0d228c5733d5.png)

> Warning : The tool currently only charts data stored on MIDI track [2]. This will be changed in later updates

## Step 3 : Setup your initial animation object.

After you've loaded the song and chart files, You can get your sprite sheet into the transition section; 
This will allow you to preview your animation along with the music you've loaded.

* Click on the `Sprite Sheet` and select your starting animation from the popup

You should now be able to preview the animation, by hitting `Play / Pause` in the preview section.<br />
![preview](https://user-images.githubusercontent.com/42328288/120867422-e6391e00-c55f-11eb-8484-0a61233d0154.png)

**Adding the initial Transition Object**
* Make sure you set the set the current beat to `0` by clicking `Stop / Reset`
* Click the `Add Transition` button
* The transition should now appear Transition Log under the `Charting` section.

It should look like this :<br />
![transition_object](https://user-images.githubusercontent.com/42328288/120868381-f225df80-c561-11eb-9f2a-3083c0897547.png)

## Step 4 : Add additional transitions

* Play through the song until you reach the part you want to add the transition at, then pause.
* Load the desired `Animation` / `Fx Sheet` / `Hit Sound` / `Transition Sound` into the transition generator
* Select whether or not the animation can `Loop without input` (`Don't loop without input` is recommended if the transition isn't the first or last animation)
* Click `Add Transition`

The transition should be logged like so:<br />
![transition_object_2](https://user-images.githubusercontent.com/42328288/120872362-8ac15d00-c56c-11eb-9891-1fef230eb806.png)

> Tip : If you add a transition on a beat that already has one, It will be overwritten.

> Warning : Make sure you add a "Final" or "Finishing" transition on the last beat of the song to let the game know when to end the level.

## Step 5 : Generate Chart

* Click the generate chart button; All of your files should be in the correct place.

![generated](https://user-images.githubusercontent.com/42328288/120872537-0f13e000-c56d-11eb-92fc-1264d9f9a1ce.png)

* The chart file should look something like this

![image](https://user-images.githubusercontent.com/42328288/120872764-9b260780-c56d-11eb-8b78-7d723089bd65.png)

## Step 6 : Add mod to game

The last step is simple. Just mode the folder containing all of the files and the `Chart.cfg` in the the `Mods` folder where you installed Beat Banger.

![move_to_mods](https://user-images.githubusercontent.com/42328288/120873082-aa598500-c56e-11eb-8302-47881b1fe7fe.png)

### AND YOU'RE DONE!!!

![image](https://user-images.githubusercontent.com/42328288/120873111-c65d2680-c56e-11eb-99a7-e725970bb0ea.png)









 