# Lighting and Sound

## The Chandler Groups/Cues system
[[/images/chandler/groupsoverview.webp|Events]]
[[/images/chandler/commander.webp|Events]]

Chandler began as a sound and lighting console but is now much more than that.  Here we will use it to play some music.

Go to the "Editor" tab in the nav bar. Find the settings link and make sure your media folder is included in the list.

(Note: Starting in 0.80.0, the Chandler boards will become objects stored in groups, and you'll need to go to the modules page, create a new module, and add a Chandler Project to a module).  The link to the editor will be in the modules page rather than the top bar as before.

### Groups

Now on the main Chandler Editor page, enter a name in the box and click "new group".

A "group" is a container that may have any number of "cues". If you're used to very simple standalone lighting systems, each group is like it's own separate virtual device.


### Create a cue

Fill in a name in the groups dialog, and select "Add Cue" or "Clone Cue" to create a new cue or clone the current cue.

### Make a cue from a media file

Now click the group's title. In the group editor you'll see a list of cues. Open the "Cue Sound/Media" section and use the media browser
to find your files.  Click "New" in the file's action to create a new cue that plays this sound.  

You can also click "Set" to add the sound to a manually created cue, or "New(Slide)" to create a cue which plays the file as a slide on a web player rather than through directly connected speakers.

Cues have a length, and if the length is not zero, they automatically go to the next cue after that many seconds.

Cues automatically created from a sound are set to "Relative Length", which means the cue length is a number of seconds after the sound ends, not an absolute duration.  They also have the length set to 0.01 to make the cue end immediately after the sound ends.  The Cue Sound/Media section has a checkbox to enable or disable relative length.

They length isn't set to zero, because if the length were zero it would mean the cue should not automatically end.



## Simplified Commander View

Now, visit the Commander page(Accessible from the module that contains the board).

Click your new group, and you'll see a list of cues in that group.  Click your new cue,
and it will start playing.

In the simplified view you cannot create or edit cues, only jump between them, set the alpha, add time, and use any event buttons or inputs that groups may have.

It is somewhat similar to a "run" as opposed to edit mode, but Chandler does not
have separate modes, just views.


### Crossfade between sounds

[[/images/chandler/group_settings.webp|Events]]

Add another sound cue just as you did before.  In the global Group Settings tab, you'll find a crossfade option. Set it to 5 seconds.  
Now sounds cues will start fading out 5 seconds before the actual end and there will be a smooth crossfade!

You can also set fading on a per-sound basis. 0 generally means "Use group default" with most of these settings.

### Setting up DMX universes

[[/images/chandler/universe_setup.webp|Events]]

Entec, Enttec open, and internal tag point control universes are supported. ArtNet is also supported but not currrently
covered by automated or recent manual tests.

On the DMX universe setup box(Found on the settings page), you first have to click "Update settings" for your changes to take effect!

### Setting up DMX fixtures

While you can just set raw cue values, it is much easier to create "fixtures".  First you'll need to tell the system what types of fixtures you have. To do this, go to the fixture assignments tab and create a fixture, and set the types and names for its channels.

[[/images/chandler/fixture_type.webp|Fixture Types]]

You can also import from OP-Z formatted fixture data. Check out the [Open Fixture Library](https://open-fixture-library.org/) for premade fixture definitions.


After this, you'll need to set up your fixture assignments. A fixture assignment just says "There is a fixture of this type, at this start address, on this universe".

[[/images/chandler/fixture_assignments.webp|Fixture Assignments]]


### Add Lighting to Cues

[[/images/chandler/channels_view.webp|Channels View]]

Click your cue name and select the channels tab.

Here you can add raw DMX channels or lighting fixtures the the cues.
The lighting values will fade in when entering the cue.

[[/images/chandler/cue_dmx.webp|DMX]]

If a cue is set to "track", then it will maintain any existing values from previous cues until they specifically overridden, or you go to a cue without backtracking.


The alpha slider will act as a "master dimmer" if there are no other groups, because the "background" is all zeros/black.

Fixtures may also have fixed value channels that will always be a certain value regardless of groups.

If "backtrack" is enabled for the group, then when you jump to a cue out of order, all lighting values from the intervening cues you skipped will be applied as if you visited each in order.

### Presets

A preset is a set of lighting values that can be quickly applied to a fixture.
Presets can affect some or all of a fixture's channels.

Fixtures named "name@fixture" or "name@type" are specific to a fixture or fixture type.

In any cue, every fixture will have a save and presets option.  Presets can
be edited from the top bar "Presets" dialog.


### Layering
[[/images/chandler/blend_args.webp|Blend Mode Settings]]

Groups act like "layers", which blend like Photoshop/GIMP layers. 
If you have a 50% alpha group, the lighting values will be halfway between
the group's values and whatever is below it.

Just like image editing software, there are alternate blending modes including HTP(Highest Takes Priority), and flicker, which gives a realisting
candle/fire flicker effect.

### No-Code visual programming
[[/images/chandler/cuelogic.webp|Events]]

Proper tutorial coming soon, for now see the [programming model](03.1%20-%20The-Chandler-Visual-Programming-Model.md)