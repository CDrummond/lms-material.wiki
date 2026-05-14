Material can send status updates, current toolbar colors, and active player id,
to native Android (and iOS?) applications. To enable this in material, pass the
`nativeStatus`, `nativeColors`, and `nativePlayer` query parameters, e.g.:

* `http://<yourserver>:9000/material/?nativeColors&nativePlayer&nativeStatus`

The complete list of 'native' interfaces can be found in [Section 13 URL query parameters](13-URL-query-parameters).

# Android `Javascript` interface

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

# Console

If `c` is used as the URL query parameter value (e.g. `nativeStatus=c`) then Material will output information to the browser's console. The specifics of this will vary with the native method. If this method is to be used in your app you can first use this URL query parameter in a standard desktop browser and inspect the output in the console tab.

# WebKit handler

If `w` is used as the URL query parameter value (e.g. `nativeStatus=w`) then Material will post a message to a WebKit handler. This will be a string containing the same information as if `c` were used.
