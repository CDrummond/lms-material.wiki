As LMS is served over HTTP, and not HTTPS, Chrome/Chromium will show an 'insecure site' warning when accessing the page, and this is mainly visible when Material is saved as a WebApp, or shortcut. This can be disabled via chrome's flags:

1. Enter 'chrome://flags' into address bar
2. Search for 'Insecure origins treated as secure'
3. Add 'http://SERVER:9000' (no quotes, and replace SERVER with IP, or hostname, of LMS server)
4. Click 'Relaunch'