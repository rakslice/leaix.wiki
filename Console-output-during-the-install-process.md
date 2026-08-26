([Moved.](https://codeberg.org/rakslice/leaix/wiki/Console-output-during-the-install-process) As of 2026/Aug/26 I'm moving this wiki to codeberg; the content here has been abandoned in place.)

There's a bunch of normal `dmesg` style console output that is disabled during the install process, I guess to prevent potentially "scary" messages from messing with the "clean" install.

However this is a problem and a half when you're trying to test driver modifications on mystery hardware where you basically have to run it as part of the install process for practical reasons.

After lots of hunting around I found out that they just put in a wings-fall-off switch basically.
To re-enable output:

```
extern int NOCONS;
NOCONS = 0;
```