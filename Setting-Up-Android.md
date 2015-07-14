#### Getting Started on Android

In this tutorial, we exclusively use the eclipse IDE, but you are able to choose any IDE you wish.

#### Necessary Software

Your first step in getting started with Android development is to download and install the following:

  * [Java JDK](http://www.oracle.com/technetwork/java/javase/downloads/) - Make sure you download and the install the whole JDK, not just the runtime environment.
  * [Eclipse IDE for Java Developers](http://www.eclipse.org/downloads/)
  * [Android™ SDK](http://developer.android.com/sdk/)
  * [ADT plug-in for Eclipse](http://developer.android.com/sdk/eclipse-adt.html#installing) - install after Eclipse is installed, and be sure to restart Eclipse after the plug-in installation

#### Modifying your AndroidManifest.xml

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.BLUETOOTH"/>
<!-- Required to check if WiFi is enabled -->
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

Declare your background service for the SyncProxy:
```xml
<service android:name=".AppLinkService"></service>
```
Declare the receiver and specify the intents to receive:
```xml
<receiver android:name=".AppLinkReceiver">
<intent-filter>
     <action android:name="android.bluetooth.device.action.ACL_CONNECTED" />
     <action android:name="android.bluetooth.device.action.ACL_DISCONNECTED"/>
     <action android:name="android.media.AUDIO_BECOMING_NOISY" />
</intent-filter>
</receiver>
```
### Adding AppLink™ Code
