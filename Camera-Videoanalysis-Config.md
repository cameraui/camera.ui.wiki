## Videoanalysis

If your camera cannot send motion messages via FTP, SMTP or MQTT, you can also use camera.ui's own video analyzer. This analyzes the stream constantly and notifies you when motion is detected

More information about videoanalysis: [Videoanalysis](https://github.com/seydx/camera.ui/wiki/Videoanalysis)

**Example:**

```json
"name": "My Camera",
"videoConfig": {
  ...
},
"videoanalysis": {
  "active": true
}
```


#### Info

| Attributes | Required | Usage | Default | Options |
|------------|----------|-------|---------|---------|
| active    |          | Activates Video Analysis for motion detection (a low resolution sub stream is preferred or prebuffering enabled) | false | true/false
