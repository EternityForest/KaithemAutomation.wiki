Chandler's Digital Signage feature allows you to create web-based slideshows, info displays, and the like.

The way it works is that every scene has a special slideshow view, which can be loaded in a browser, allowing that browser to become a media display for the scene.

Every cue can have a "slide", a audio, video, or image file to play in the slideshow view page.

It can also have text.  By default, cue text shows in a sidebar that only appears if there is text, but you can customize everything.



## Setup a kiosk the easy way on a headless Pi!

Get a fresh RasPi OS image.  Use the raspi imager tool to set up the network stuff.

SSH in and run these commands.  They reconfigure a whole lot of stuff, including protecting the disk against excessive writes, so only run this on a fresh image dedicated to the cause.


As the default user, run:

```bash
sudo make root-install-system-dependencies
sudo make root-use-pipewire-jack

# Note: These root functions assume that everything will run under the
# default user. If installing as a different user, pass KAITHEM_USER to make.
sudo make root-install-sd-protection
sudo make root-install-linux-tweaks
sudo make root-install-kiosk

make user-max-volume-at-boot
make user-start-kaithem-at-boot
sudo reboot now
```

Now it will boot into a fullscreen kiosk browser pointed at Kaithem's home page.  Log in at
PIHOSTNAME.local:8002 using your RasPi username and Password, kaithem will run as your default user(uid1000).

To change the page, you can pass KIOSK_HOME=url to make.

If you want to change that default page, go to the Kaithem Settings and set the homepage to redirect to your URL of choice(Use PIHOSTNAME.local:8002 /index to get back to the real homepage).

To update, do a `make update` in /opt/KaithemAutomation,  then rerun `make user-install-kaithem`.


### No sound from the browser?

Go to the kaithem GUI and select your output for the kiosk mixer channel.

If there is no mixer channel, make one and set the input to Chromium.  Or wait a minute, mixer channels somethines don't load immediately at boot. Then save it as the default.


### Instant digital signage

If you are trying to do digital signage, go to Settings > File Manager(Public webserver files) and upload a .mp4 file.
It will detect that the file is in the public folder and give you a digital signage link button.

Set your homepage to redirect to that link, you should be done!

#### Signage with audio

Audio is managed through the Kaithem mixer.  It should work out of the box if you're using the headphone jack.

Otherwise if using HDMI, or if you want to remotely adjust volume, go to the mixer and make sure that channel has the output you want selected, and that the input matches Chromium's name. You can also add effects like EQ from this page.  Don't forget to save the setup as the default!


## Custom Layouts

Customizing the layout is done with basic HTML. The slides will show in the media-player element. Using the attribute v-html="cueText" fills that element with whatever the current cue text is.

## Variables

You also have access to special variables. {{clock}} shows the server's time, {{countdown}} shows time left in the current cue, if the current cue is a timer.  

These variables can be used in both the cue text itself and the layout.

You can also define new variables. In your cue logic, you can use setSlideshowVariable commands to send these variables to any scene.

Custom ones must start with "var" and they cannot be read.  For simplicity, slideshow variables only go from logic to screen.

## Telemetry

From the Chandler Editor page,  you can see all currently connected web media displays. You can assign them a friendly name to help keep track of them. You can command them to play a test sound to identify and test them, and remotely refresh them.

If media playback is blocked and needs manual interaction you will see an error. Usually this just means someone didn't enable autoplay in the settings and someone needs to turn it on or click the page.

If they are running Chrome, you will also be able to see the battery and charge status.
