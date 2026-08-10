As of v2.6.2 Material can send notifications from the LMS side to the web-app. Notifications are invoked by sending JSONRPC messages to LMS. For example, this can be accomplished with `curl` as follows:

```
curl 'http://localhost:9000/jsonrpc.js' --data-raw '{"id":0,"method":"slim.request","params":["",["material-skin", "send-notif", "type:info", "msg:The message"]]}'
```

* The `type` parameter accepts 5 values:
   - `type:info` shows a brief message
   - `type:error` shows a brief error (red background) message
* The message body itself is sent with the `msg` parameter.
* `client:id` (e.g. `client:01:02:03:04:05:06`) may be passed to restrict the display to Material instances that currently have the specified player as the active player.
* `timeout:seconds` may be passed with `type:error` or `type:info` to control how long these are shown for.

Other plugins can invoke using `executeRequest` as shown:
```
Slim::Control::Request::executeRequest(undef, ['material-skin', 'send-notif', 'type:info', 'msg:'.$message, 'client:'.$client->id, 'timeout:5']);
```