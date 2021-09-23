# Introduction

Material-Skin is a HTML5/Javascript user-interface for Logitech Media server, suitable for mobile and desktop usage.

For more information, please refer to the [User Guide](https://cdn.statically.io/gh/d6jg/material-documentation/master/html/Material%20Skin.html).
This guide is on a separate github page, and is authored by Jim Gooch.

## Installation

1. Open the LMS web page (e.g. `http://localhost:9000`)
2. Click on Settings
3. Select the Plugins tab
4. At bottom of the page add the repo URL: `https://raw.githubusercontent.com/CDrummond/lms-material/master/public.xml`
5. Install the plugin and enable as usual

NOTE: This should no longer be necessary, as Material is now an official
3rd-party add-on.

## Usage

1. Access the skin through `http://<yourserver>:9000/material/`
2. Select "Add to Home screen" on your device, if supported.

### Selecting mobile or desktop

Material should automatically choose mobile or desktop layouts, but you may also
force one or the other.

* `http://<yourserver>:9000/material/?layout=mobile` will force mobile layout
* `http://<yourserver>:9000/material/?layout=desktop` will force desktop layout

You can also launch Material straight into its desktop now-playing screen,
using:

* `http://<yourserver>:9000/material/now-playing`

### Selecting start-up player

Material will restore the previously used player on start-up. To accomplish
this, it stores the player's ID (its MAC address) in your browser's local
storage. If you clean cookies, etc, then this setting will be cleared. As an
alternative, you can specify the player's name (URL encoded) or its MAC address
in Material's URL as follows:

* `http://<yourserver>:9000/material/?player=Player%20Name`
* `http://<yourserver>:9000/material/?player=01:02:03:04:05:06`

### Selecting initial page

Material will start on the last used page by default. For the mobile layout, you
may specify the initial page in the URL query. Valid values are; `browse`,
`now-playing`, and `queue`. e.g:

* `http://<yourserver>:9000/material/?page=now-playing`

# Player Icons

Material will show icons for players in its menu, 'Manager players' dialog, and the
'Information' dialog. To do this it maps from the player's model and type to a
designated icon. When using the SqueezeLite player, Material will use a generic
speaker icon, but this can be changed by using the `-M` commandline argument for
SqueezeLite (e.g. `squeezelite -M SqueezeLiteBT`). The following names can be used:

1. `SqueezeLiteBT` Bluetooth icon
2. `SqueezeLitePCP` Raspberry Pi icon
3. `SqueezeLiteLinux` Generic Linux tux icon
4. `SqueezeLiteFedora` Fedora logo
5. `SqueezeLiteUbuntu` Ubuntu circle of friends
6. `SqueezeLiteRedHat` Fedora style hat
7. `SqueezeLiteSuse` Suse gecko
8. `SqueezeLiteArchLinux` Stylised A
9. `SqueezeLiteWin` Windows logo
10. `SqueezeLiteMac` Apple logo

# Actions

You can specify a set of 'actions' to be triggered when the page is loaded. This
is achieved by passing the `action` query parameter one or more times. This uses
the following syntax:

* `http://<yourserver>:9000/material/?action=name/comma-separated-params/player`

`name` being the name of the action, `comma-separated-params` is (as its name
implies) a list of comma-separated parameters to pass to the invoked action,
`player` allows you to (optionally) specify that the action will only occur when
the indicated player is present.

* `http://<yourserver>:9000/material/?layout=desktop&action=expandNowPlaying/true`
will open the desktop-layout with the now-playing page expanded (which is
similar to `http://<yourserver>:9000/material/now-playing`)

* `http://<yourserver>:9000/material/?layout=mobile&action=dlg.open/playersettings,-,alarms`
will open the player settings dialog, and scroll the 'Alarms' section into view.
`-` is used to tell the player settings dialog to act on the currently active
player. Therefore, to be truly useful the `player=` query parameter should also
be used. e.g. `http://<yourserver>:9000/material/?layout=mobile&player=Bedroom&action=dlg.open/playersettings,-,alarms`

# Hidding elements

You can specify a set of elements that can be hidden. This is achieved by
passing the `hide` query parameter and specifying a comma-separated list of
items. Currently only `mini` (to hide the mini player launch button), `notif`
(to hide the lock screen and notification control settings), `launchPlayer` (to
hide the launch player setting), and `scale` (to hide option for larger
elements) may be specified. e.g.

* `http://<yourserver>:9000/material/?hide=mini,notif`

This query parameter is only intended to be used by applications wishing to
embed Material such as [the Material Skin android app.](https://github.com/CDrummond/lms-material-app)

# Debugging

Material uses LMS's JSONRPC and Cometd interfaces to send commands and receive
updates. To see (some) of the messages Material sends, and the messages
received, start Material as follows:

* `http://<yourserver>:9000/material/?debug=json` for JSONRPC
* `http://<yourserver>:9000/material/?debug=cometd` for Cometd
* `http://<yourserver>:9000/material/?debug=libcometd` to enable debugging from
libcometd
* `http://<yourserver>:9000/material/?debug=json,cometd,libcometed` for all

# Cache

Material caches artist and album lists, to speed up subsequent listings. This
cache should automatically be recreated when LMS's music DB is rescanned. To
manulaly clear this cache, start Material as follows:

* `http://<yourserver>:9000/material/?clearcache`

# Customisation

If you wish to modify the look or layout of Material, you can do so by placing
CSS files within a `material-skin/css/` sub-folder of your LMS's `prefs` folder.
These should be named as follows:

* `prefs/material-skin/css/desktop.css`
* `prefs/material-skin/css/mobile.css`

You may also specify the custom CSS as part of Material's URL, therefore
allowing per-device CSS changes. e.g.

* `http://<yourserver>:9000/material/?css=my-phone` will use
`prefs/material-skin/css/my-phone.css` as the custom CSS file.

## Themes & colours

To install custom themes, place CSS files within a `material-skin/themes/dark/`
or `material-skin/themes/light/` sub-folder of your LMS's `prefs` folder. For
colours, place CSS files within `material-skin/colors/` sub-folder. e.g.

* `prefs/material-skin/themes/dark/New-Theme.css`
* `prefs/material-skin/colors/pink.css`

This will add an `New Theme` entry to Material's theme selector, and add pink
to the colour choice. The format of these filse should be based upon one of
Material's existing theme, or colour, files.

## Custom menu entries and actions

Material will look for `material-skin/actions.json` within your LMS's `prefs`
folder. If found, then Material will add the actions listed in the `system`
section to the main menu, `settings` to the 'Settings' sub-menu of the main menu,
`server-dialog` to the menu on the server settings dialog, `allplayers` to all
players, `artist` to menu shown via `(..)` button when listing an artist's albums,
`album` to menu shown via `(..)` button when listing an albums's tracks, likewise
`year` and `genres`, `track` to the now-playing context menu, or you may create a
section matching a specific player's MAC address. This file has the following
format:

```
{
  "system":[
    {
      "title":"A page to embed in Material",
      "iframe":"http://address/to/embed",
      "locked":true,
      "icon":"link",
      "toolbar":{
        "title":"Title \u2022 $NAME"
      }
    },
    {
      "title":"A page to launch in a new window/tab",
      "weblink":"http://some/site"
    },
    {
      "title":"A command to run on the LMS server",
      "command":"ls /tmp/ &",
      "prompt":"Do this command?"
    }
  ],
  "settings":[
    {
      "title":"A settings page",
      "weblink":"http://some/site?lang=$LANG"
    },
  ],
  "server-dialog":[
    {
      "title":"Say Hello",
      "script":"window.alert('Hello')",
      "svg":"hello"
    }
  ],
  "allplayers":[
    {
      "title":"A command to run on the LMS server",
      "command":"echo \"Player MAC:$ID Player Name:$NAME\""
    },
    {
      "title":"A command only shown if browser URL hostname is 127.0.0.1 or localhost",
      "command":"blah_blah",
      "localonly":"true"
    }
  ]
  "ab:cd:de:01:02:03":[
    ...
  ],
  "artist":[
    {
      "title":"Dynamic playlists",
      "lmsbrowse":{
        "command":["dynamicplaylist", "mixjive"],
        "params":["artist_id:$ARTISTID"]
      },
      "svg":"dice-list"
    }
  ],
  "album":[
    {
      "title":"Dynamic playlists",
      "lmsbrowse":{
        "command":["dynamicplaylist", "mixjive"],
        "params":["artist_id:$ALBUMID"]
      },
      "svg":"dice-list"
    }
  ],
  "track":[
    {
      "title":"Show album details",
      "weblink":"http://some/site/$ALBUMID"
    },
    {
      "title":"Copy file location",
      "script":"lmsCommand('$ID', ['status', '-', '1', 'tags:u']).then(({data}) => {copyTextToClipboard(decodeURI(data.result.playlist_loop[0].url));});",
      "icon":"file_copy"
    }
  ],
  "notifications":[
    {
      "id":"xxx",
      "script":"bus.$emit('showMessage', 'Hello')"
    }
  ]
}
```

`iframe` URLs are loaded within Material (as happens for server settings, etc),
and `weblink` URLs are loaded in a new window (or tab). `command` is a command
to run on the LMS server. NOTE: No validation takes place, and commands are invoked
as is. If LMS is on Linux then use `&` to run a command in the background - otherwise
you could stall LMS. `script` should contain valid javascript and will run
in the user's browser. `lmscommand` should be an JSONRPC command. Likewise, `lmsbrowse`
should be a JSONRPC command which will produce a list of items. `lmsbrowse` has
`command` and `params` parts; LMS list commands have a start position and count
argument. `lmsbrowse` will build the full JSONRCP command as follows: 
[`lmsbrowse.command`, 0, 25000, `lmsbrowse.params`]

`"locked":true` will hide the action until the password entered in Material's
settings page matches that set in the Material Skin server settings.

`icon` can be set to the name of an icon from the Material icon font. See [https://material.io/resources/icons/?style=baseline](https://material.io/resources/icons/?style=baseline) for a
list of icons that can be used.

If `icon` is not set, then `svg` maybe used to specify an SVG image instead. This
should be the SVG filename **without** path or extension. Either a Material shipped
SVG can be used, or an SVG file installed into `material-skin/images/` within
your LMS's `prefs` folder. Material will recolour any `#000` fill or stroke in
the SVG with Material's text colour.

Set `prompt` to a query string to confirm with the user whether to perform the
action or not.

`toolbar:title` may be used to specify the title shown in Material's toolbar when
using an embedded iframe.

`$ID` will be replaced by the player's ID (its MAC address), and `$NAME` will
be replaced by the player's name.

`$HOST` will be replaced with the hostname from the page's URL (i.e. `window.location.hostname`)

`$LANG` will be replaced with LMS's language setting.

`$ARTISTID`, `$ARTISTNAME`, `$ALBUMID`, `$ALBUMNAME`, `$TRACKID`, `$TRACKNAME`,
`$TRACKNUM`, `$DISC`, `$GENREID`, `$GENRENAME`, `$COMPOSER`, and `$YEAR` will
be replaced with the relevant track details. This is **only** for actions in
the `track` section.

If you have multiple players, then player actions will be accessible from the
'Manage players' dialog. Player actions will be listed in the menu accessible
from the `Player settings` dialog toolbar.

The `notifications` section is for actions invoked from notifications and is
described later on. These actions have an `id` parameter instead of `title` as
they are linked via `id` and no `title` is ever shown.

## Custom javascript

Material, as of v1.9.0, can also load a user-created Javascript file. To use this,
place your javascript in:

* `prefs/material-skin/custom.js`

## Custom icon and window title

By default Material use 'Logitech Media Server' as its window title, and has its
own icon. These can be overridden (as of 2.6.1) by specifying alternatives in
Material's server-side preference file - `prefs/plugin/material-skin.prefs` - e.g.

```
windowTitle: 'Alternative Title'
shortTitle: 'ST'
icon: '/path/to/standard/icon.png'
iosIcon: '/path/to/ios/specific/icon.png'
```

## Hiding LMS settings sections

To hide an LMS setting section you need to know the ID of an element within the
section. Material will then traverse its parents until the `settingSection` is
found - and then this is removed from the DOM. IDs are specified in Material's
server-side preference file - `prefs/plugin/material-skin.prefs` - as a comma
separated list - e.g. the following would hide the media dirs section:

```
hideSettings: 'mediadirs1'
```

# Native applications

Material can send status updates, and current toolbar colors, and active player id,
to native Android (and iOS?) applications. To enable this in material, pass the
`nativeStatus`, `nativeColors`, and `nativePlayer` query parameters, e.g.:

* `http://<yourserver>:9000/material/?nativeColors&nativePlayer&nativeStatus`

Your Android app then needs something like the following:

```
public class MainActivity extends AppCompatActivity {
    ...
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        ....
        webView.loadUrl("http://<yourserver>:9000/material/?native");
        webView.addJavascriptInterface(this, "NativeReceiver");
    }

    @JavascriptInterface
    public void updateStatus(String status){
        // 'status' is JSON string
    }

    @JavascriptInterface
    public void updatePlayer(String playerId){
    }

    @JavascriptInterface
    public void updateToolbarColors(String topColor, String bottomColor){
    }
}
```

# Notifications

As of v2.6.2 Material can send notifications from the LMS side to the web-app.
Notifications are invoked by sending JSONRPC messages to LMS. For example, this can
be accomplished with `curl` as follows:

```
curl 'http://localhost:9000/jsonrpc.js' --data-raw '{"id":0,"method":"slim.request","params":["",["material-skin", "send-notif", "type:alert", "msg:The message"]]}'
```

* The `type` parameter accepts 4 values; `type:info` shows a brief message,
`type:error` shows a brief error (red background) message, `type:alert` shows the
message within a dialog, `type:update` shows an update available icon next to main
menu button and info in the 'Information' dialog
* The message body itself is sent with the `msg` parameter.
* `cancelable:1` can be passed with `type:alert` to allow user to cancel these
by closing the dialog
* `title:string` needs to be passed with `type:update` to provide the title text
shown in the 'Information' dialog

`type:alert` and `type:update `messages are 'remembered' by the LMS side. When a new
instance of the web-app is started, or the page refreshed, the web-app will query LMS
for the last notification and will show this again. To clear this you need to send a
`type:alert`, or `type:update`, message with `msg:-` as the message parameter.

## Invoking an action from `actions.json`

The message part of a notification can be HTML code, and within this you may insert
links that when clicked will invoke an action from `actions.json`. For example, the
following would show "Click me" in a dialog box, and when "Click me" is clicked the
action within the `notifications` section of `actions.json` that has `"id":"xxx"`
will be invoked.

```
curl 'http://localhost:9000/jsonrpc.js' --data-raw '{"id":0,"method":"slim.request","params":["",["material-skin", "send-notif", "type:alert", "msg:<a href=\"msk:xxx\">Click me</a>"]]}'
```