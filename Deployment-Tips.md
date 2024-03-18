Not directly related to Kaithem itself, just random stuff that may be helpful.

## Browser Support issues

Kaithem was not designed to support older browsers like IE, it likely won't work well.  Any recent one should be fine, but it is primarily tested with Chrome.

## Using web features on insecure connections

If you are on a private network, and sure that nothing you are doing is particularly security-critical, you can add your server to a whitelist which treats it as if it were HTTPS.

chrome://flags/#unsafely-treat-insecure-origin-as-secure

This should only be used very carefully, on a secure private network.

Be warned that Google may decide to take this feature away at any time, and you should probably not rely on it.