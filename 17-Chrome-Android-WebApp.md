Current versions of Chrome on Android open Material (when saved to home screen) as a new tab, which breaks the WebApp look+feel. This, AFAIK, is due Chrome not treating LMS as a WebApp due to it being served over HTTP and not HTTPs. However, you can (for the moment at least) revert back to Chrome's previous behaviour (so opening Material as if its an app) using the following steps:

**Steps**

1. Open chrome
2. Go to "chrome://flags"
3. Search for "unsafely-treat-insecure-origin-as-secure"
4. Add "http://[NAME OR IP]:9000" (e.g. http://192.168.100.2:9000)
5. Re-launch Chrome
6. Re-add Material to home-screen


**Previous steps, no longer working!**

1. Open chrome
2. Go go "chrome://flags"
3. Search for "PWA"
4. Set "Enable the PWA Universal Install Dialog" to "Disabled"
5. Re-launch Chrome
6. Re-add Material to home-screen

After this you can safely reset the flag to "Default" 

