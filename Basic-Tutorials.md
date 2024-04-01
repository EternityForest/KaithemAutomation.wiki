# Intro
These tutorials assume you've already installed Kaithem.

## Theming
[[/images/theming/banderole.webp|Theme Example]]
[[/images/theming/fugit.webp|Theme Example]]
[[/images/theming/simple_light.webp|Theme Example]]
[[/images/theming/simple_dark.webp|Theme Example]]

Kaithem uses [Barrel.css](https://eternityforest.github.io/barrel.css/),
making it fairly easy to create new themes.  Several are included,
including an implementation of the popular [Nord Theme](https://www.nordtheme.com/)

[[/images/theming/nord.webp|Theme Example]]



## The Chandler Scenes/Cues system
[[/images/chandler/scenesoverview.webp|Events]]
[[/images/chandler/commander.webp|Events]]

Chandler began as a sound and lighting console but is now much more than that.  Here we will use it to play some music.

Go to the "Editor" tab in the nav bar. Find the settings link and make sure your media folder is included in the list.

Now on the main Chandler Editor page, enter a name in the box and click "new scene".

A "scene" is a container that may have any number of "cues". If you're used to very simple standalone lighting systems, each scene is like it's own separate virtual device.

Now click the scene's title. In the scene editor you'll see a list of cues. Open the "Cue Sound/Media" section and use the media browser
to find your files.  Click "New" in the file's action to create a new cue that plays this sound.  

You can also click "Set" to add the sound to a manually created cue, or "New(Slide)" to create a cue which plays the file as a slide on a web player rather than through directly connected speakers.

Now, visit the Chandler tab in the top bar.  Click your new scene, and you'll see a list of cues in that scene.  Click your new cue,
and it will start playing.

Cues have a length, and if the length is not zero, they automatically go to the next cue after that many seconds.

Cues automatically created from a sound are set to "Relative Length", which means the cue length is a number of seconds after the sound ends, not an absolute duration.  They also have the length set to 0.01 to make the cue end immediately after the sound ends.  The Cue Sound/Media section has a checkbox to enable or disable relative length.

They length isn't set to zero, because if the length were zero it would mean the cue should not automatically end.


### Crossfade between sounds
[[/images/chandler/scene_settings.webp|Events]]

Add another sound cue just as you did before.  In the global Scene Settings tab, you'll find a crossfade option. Set it to 5 seconds.  
Now sounds cues will start fading out 5 seconds before the actual end and there will be a smooth crossfade!

You can also set fading on a per-sound basis. 0 generally means "Use scene default" with most of these settings.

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


The alpha slider will act as a "master dimmer" if there are no other scenes, because the "background" is all zeros/black.

Fixtures may also have fixed value channels that will always be a certain value regardless of scenes.

If "backtrack" is enabled for the scene, then when you jump to a cue out of order, all lighting values from the intervening cues you skipped will be applied as if you visited each in order.


### Layering
[[/images/chandler/blend_args.webp|Blend Mode Settings]]

Scenes act like "layers", which blend like Photoshop/GIMP layers. 
If you have a 50% alpha scene, the lighting values will be halfway between
the scene's values and whatever is below it.

Just like image editing software, there are alternate blending modes including HTP(Highest Takes Priority), and flicker, which gives a realisting
candle/fire flicker effect.

### No-Code visual programming
[[/images/chandler/cuelogic.webp|Events]]

Proper tutorial coming soon, for now see:
https://github.com/EternityForest/KaithemAutomation/wiki/The-Chandler-Visual-Programming-Model

## Control Stuff with Python Code


### Creating a Module

Go to the modules page and create a new module.  On the module's page create an event.

[[/images/modules/modules_bar.webp|Module Bar]]

### Events

[[/images/modules/event_code.webp|Events]]

On the event page you get three boxes, setup, trigger, and action.  When the event loads, the setup code runs.  It is scoped like as if
it were code directly in a module.

The system will poll the trigger at a configurable rate.  When it becomes true, or repeatedly while true, the action runs.

The action is a function body, you must use the global keyword to set things declared in the setup.

All events and pages have access to a shared "module" object shared between everything in a module, and the "kaithem" API object
documented [here](https://github.com/EternityForest/KaithemAutomation/blob/master/kaithem/src/docs/kaithemobj.md)

## Create a web page

[[/images/modules/page_editor.webp|Events]]

Back on the same module UI, create a page.  You will see a page body, where you can place HTML, and also use [Jinja](https://jinja.palletsprojects.com/en/3.1.x/) templates to add dynamic content.

There is also a box for setup code that runs once when the page is set up, and handler code which runs every load.
In these you can provide variables to be accessed by the page template syntax.

You can select which permissions if any should be required to access the page.

## Use as a Network Video Recorder

First set up and connect your camera to the network.

Go to the devices page and create a new device of type "NVRChannel".

[[/images/beholder/add_device.webp|Add Device]]

Open the settings section of the device's admin page, and fill in your camera's rtsp URL in the source. Fill in the password as well. Save
your changes.

[[/images/beholder/nvr_settings.webp|NVRChannel setings]]

If you want to record, turn on "Motion Recording".   If you want to record only on detected objects, enable Object Detection
and enter the object classes you want to detect in the Object Record section.  Object Record only works if motion recording is enabled.

[[/images/beholder/device_page.webp|NVRChannel Live View]]
(Example image from: [source](https://www.publicdomainpictures.net/en/view-image.php?image=251754&picture=medieval-castle)

### Web UI for viewing

[[/images/beholder/beholder.webp|Beholder NVR View]]

For a nicer interface to view your recordings, go to the modules interface. Select the module library and load the built-in NVR module Beholder.  A tab will appear in the top nav bar.


### Change the root page

[[/images/misc/alt_homepage.webp|Alternate Homepage]]

You can set the main page to redirect to any URL.  You can always access the normal
page at /index.  Go to tools>global settings to find this option.


### Get notifications on your phone

[[/images/misc/apprise.webp|Alternate Homepage]]

Kaithem can send notifications to any target supported by [Apprise](https://github.com/caronc/apprise). Go to tools>global settings to find this option.

Check out [ntfy.sh](https://ntfy.sh/) for a very flexible and easy to use notifications platform, no registration needed!

You can also set the target to "dbus://" to get notifications on the Linux desktop.
