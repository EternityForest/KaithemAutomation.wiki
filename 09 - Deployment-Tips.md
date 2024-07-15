Not directly related to Kaithem itself, just random stuff that may be helpful.

## Browser Support issues

Kaithem was not designed to support older browsers like IE, it likely won't work well.  Any recent one should be fine, but it is primarily tested with Chrome.

## Using web features on insecure connections

If you are on a private network, and sure that nothing you are doing is particularly security-critical, you can add your server to a whitelist which treats it as if it were HTTPS.

chrome://flags/#unsafely-treat-insecure-origin-as-secure

This should only be used very carefully, on a secure private network.

Be warned that Google may decide to take this feature away at any time, and you should probably not rely on it.

## Kaithem can't do something!

Have you checked if it's a permission problem? If it's installed as a
package, it runs under it's own user.

Try one of these as appropriate

```
#For serial ports
usermod -a -G serial kaithem
usermod -a -G dialout kaithem

#For Audio, especially realtime issues
usermod -a -G audio kaithem

# RPi GPIO, and general low level interfacing
usermod -a -G gpio kaithem
usermod -a -G i2c kaithem
usermod -a -G spi kaithem

#Changing WiFi settings
usermod -a -G netdev kaithem

#Misc
usermod -a -G video kaithem
usermod -a -G uucp kaithem
```

## Help! My setup code executes twice!

Internally, the setup code is run once during the 'test compile', then
once when actually creating the event. The object created in the test
compile is deteted, so all deleters are honored. Your setup setions
should be retry tolerant anyway, but this issue may be fixed later

## Where does Kaithem store data?

By default, kaithem stores all variable data in it's "var dir".  In unzip-and-run mode
this will be inside the repo in kaithem/var, when installed with the scripts provided it
will be ~/kaithem

Everything except tag point value history is designed to be version control and external editor friendly,
things are stored as plain files, not database entries.

