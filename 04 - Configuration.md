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


### Change the root page

[[/images/misc/alt_homepage.webp|Alternate Homepage]]

You can set the main page to redirect to any URL.  You can always access the normal
page at /index.  Go to tools>global settings to find this option.


### Get notifications on your phone

[[/images/misc/apprise.webp|Alternate Homepage]]

Kaithem can send notifications to any target supported by [Apprise](https://github.com/caronc/apprise). Go to tools>global settings to find this option.

Check out [ntfy.sh](https://ntfy.sh/) for a very flexible and easy to use notifications platform, no registration needed!

You can also set the target to "dbus://" to get notifications on the Linux desktop.
