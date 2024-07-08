# Intro
These tutorials assume you've already installed Kaithem. Note that in versions before 0.85, Groups were known as Scenes.

## Theming
[[/images/theming/banderole.webp|Theme Example]]
[[/images/theming/fugit.webp|Theme Example]]
[[/images/theming/simple_light.webp|Theme Example]]
[[/images/theming/simple_dark.webp|Theme Example]]

Kaithem uses [Barrel.css](https://eternityforest.github.io/barrel.css/),
making it fairly easy to create new themes.  Several are included,
including an implementation of the popular [Nord Theme](https://www.nordtheme.com/)

[[/images/theming/nord.webp|Theme Example]]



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
