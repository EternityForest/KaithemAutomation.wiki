Chandler's Digital Signage feature allows you to create web-based slideshows, info displays, and the like.

The way it works is that every scene has a special slideshow view, which can be loaded in a browser, allowing that browser to become a media display for the scene.

Every cue can have a "slide", a audio, video, or image file to play in the slideshow view page.

It can also have text.  By default, cue text shows in a sidebar that only appears if there is text, but you can customize everything.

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
