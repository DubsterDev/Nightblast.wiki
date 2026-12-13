Starting in Nightblast version 1.0.8, other apps can request the runtime permission `com.hazelhope.dubster.nightblast.SHOW_ALERT` to show Nightblast alerts.

## Add the permission to a new app

Add the permission just like any other runtime permission in your `AndroidManifest.xml`. Just insert the following permission statement above the `<application>` tag.

```xml
<uses-permission android:name="com.hazelhope.dubster.nightblast.SHOW_ALERT" />
```

## Requesting the permission at runtime

In a compose app, you might request the permission like so:

```kotlin
val permissionLauncher = rememberLauncherForActivityResult(
    contract = ActivityResultContracts.RequestMultiplePermissions()
) { permissions ->
    // Do something with the result
}

// Launch the request
permissionLauncher.launch(arrayOf("com.hazelhope.dubster.nightblast.SHOW_ALERT"))
```

To check if the permission has already been granted, ask just like any other runtime permission:

```kotlin 
ContextCompat.checkSelfPermission(context, "com.hazelhope.dubster.nightblast.SHOW_ALERT") == PackageManager.PERMISSION_GRANTED
```

## Showing an alert

When you want to show an alert, just send a broadcast with the message and vibration. You do not need the `SYSTEM_ALERT_WINDOW` permission to launch the alert, just the Nightblast `SHOW_ALERT` permission.

```kotlin
val broadcastIntent = Intent("com.hazelhope.dubster.nightblast.SHOW_ALERT").apply {
    setPackage("com.hazelhope.dubster.nightblast")
    putExtra("MESSAGE", "Hello from my app!") // Replace with your message
    putExtra("PRIORITY", 1) // 1 is sounds and vibration, 0 is just vibrations
}
context.sendBroadcast(broadcastIntent)
```