This page is more of an essay or intro to the general concepts than a tutorial.

## Goals and History

Chandler started out as a lighting control module, but has grown some visual programming features that I thought might be interesting enough to write up on their own.

The first thing to know is that this is meant for absolutely trivial programming, to a degree that can hardly even be called programming at all.    

Any "Real" programming was never intended to be possible, and plenty of Python hooks exist if it is needed.   

Even things as basic as reusable functions don't exist.  An explicit goal is that the system shouldn't let you make stuff that an average end user(Imagine someone with Excel experience and no trouble setting up a WiFi router) can't learn in minutes.

## Scenes and Cues

The model is essentially a set of very extended finite state machines that can be edited visually.

State machines are called "Scenes" here, and states are called "Cues".  An active scene is always "on" a particular cue.

There is always one cue called "default" that scenes begin in.


Every Cue has a duration, if nonzero it goes to the next cue. Cues are an ordered list, and the default is usually just the next cue in sequence, however, it can be set on a per-cue basis.

The duration can also be randomized, and the next cue can be random as well.  Every cue also has a probability setting that affects how likely it is to be chosen.


Cues can have a sound associated, or even a video, image, or HTML slide(Every scene has a player URL that plays the active slide in a web browser, meaning they can be used for digital signage).

### Lighting and sound
Since it is still a full lighting control system, cues can have lighting control values attached(Lighting control interfaces are configured globally) and Photoshop-inspired blend modes between layered scenes.

Every cue has an "alpha" value, which affects it's opacity when blending and the volume of any sounds it might play.

Cues can have selectable per-cue sound outputs to make use of multiple soundcards, or the output can be specified on a per-scene basis.




## Cue Logic

The builtin features are enough to cover almost all intended use cases, but for the remaining bit of functionality, cues can have logic.

Logic is in the form of ITTT-style rules attached to specific cues, inspired by DRAKON and Ladder Logic but greatly stripped down.

When a global event happens, all currently active cues respond by firing the actions.  Events can also be sent directly to a specific scene.
"events" can be either named events something else sends, or spreadsheet-inspired =expressions that fire when the expression is true.

Some actions are tests that terminate that rule if the condition fails.  They can set variables, and new actions can be defined in Python code. Actions can also trigger scenes to go to other cues.  If the action causes a cue to exit, any remaining rules in that cue are cancelled.


Within expressions, you have access to the value of [Tag Points](https://github.com/EternityForest/KaithemAutomation/wiki/Tag-Points), which are essentially variables with extra features. Tags live in a global list shared between everything on the Kaithem server, and most features make use of them.

## Scene UI

Scenes are not just state machines with actions, they are also user-visible objects with configurable UI in the runtime mode.

In both the edit and runtime pages, there is a listing of scenes, and each one has a configurable UI box.

Scenes may have tag points set as displays or inputs.  These show in the scene overview as boxes, switches, or meters, and can used similar to inputs and outputs in a spreadsheet.


Scenes may have action buttons that fire an event within that scene. They can even have a URL that displays in an iframe in the scene overview(Which can be hidden in "compact mode") allowing the scenes overview to effectively serve as a full dashboard.


