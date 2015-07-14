#### [WIP] Getting Started on Android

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

Declare your background service for the smartdevicelink.proxy:
```xml
<service android:name=".SDLService"></service>
```
Declare the receiver and specify the intents to receive:
```xml
<receiver android:name=".SDLReceiver">
<intent-filter>
     <action android:name="android.bluetooth.device.action.ACL_CONNECTED" />
     <action android:name="android.bluetooth.device.action.ACL_DISCONNECTED"/>
     <action android:name="android.media.AUDIO_BECOMING_NOISY" />
</intent-filter>
</receiver>
```
### Adding smartdevicelink Code

The key feature of the Android™ implementation is Auto/Remote-start; this enables an application that is NOT running on the phone, i.e. the main activity has not been started by the user, to appear in smartdevicelink's 'Mobile Applications' menu. This allows smartdevicelink to trigger the app to start upon Bluetooth connection. On Android™, this is accomplished by creating a service that instantiates SdlProxy (and re-instantiates as necessary).

A very important note is that an instance of SdlProxy cannot be reused after it is closed and properly disposed of. Instead, a new instance must be created. Only one instance of sdlProxy should be in use at any given time. For example, reasons to dispose and create a new proxy include: exiting the app on the phone, ignition off, Bluetooth toggle, and a Bluetooth disconnection from smartdevicelink. Implementations of all of these will be discussed below.

This auto-start functionality can be seen in the Hello smartdevicelink Android™ sample app. There are four java files to review, plus the AndroidManifest.xml file:
* MainActivity.java: starts and stops SDLService and LockScreenActivity under certain conditions.
* SdlReceiver.java: listens for Android™ OS Broadcast intents, start and stops SDLService based on intents.
* SdlService.java: enables auto-start by creating a SDLProxy, which then waits for a connection from SDL®. This file also sends and receives messages to and from SDL® after connected.
* LockScreenActivity.java: throws up lock screen on phone when app is running through SDL® while driving.

### Main Activity

Start the SDLProxy

In onCreate() in your main activity, you need to add a method to start the Sdl™ service so that the app is listening for a SDL® connection in the case the app is installed while the phone is already connected to SDL®. (Thus, the app will not receive any Bluetooth® events). See the startSdlProxyService() method in MainActivity.java.

### Automatic Resets of the SyncProxy
Reasons to automatically reset the SyncProxy:
1. main activity crashes
2.	user exits the app on the phone

In both cases, it is a best practice to remove your app name from SDL's menu by resetting the proxy. To a user, it makes sense that 'shutting down' the app on the phone also 'shuts it down' on SDL® and removes it from the menu. This will also help to avoid user confusion, such as, the main activity crashing the phone, but the app still working through SDL® from the background service.

The current proxy must be disposed and recreated in the above scenarios.

By calling proxy.resetProxy(), you will both dispose the current proxy and create a new proxy with one RPC call. It is important to create a new proxy so that if a user chooses to "Find New Apps" on SDL®, the app will be found again. Thus, within onDestroy(), you should perform a check if the service is currently running (meaning the SdlProxy has been created). If it is running, it should reset.

See the endSdlProxyInstance() method in MainActivity.java.

### User Reset of the SdlProxy
You may find it valuable to add a settings option, a button on the lockscreen, or a toggle switch that will 'reset' the proxy; effectively ending the current connection, if one exists, disposing the current proxy, then creating a new one that SDL® is able to connect to.


In the Hello smartdevicelink™ app, you can see an example of a 'reset SDL connection' settings option. This button press first calls the endSdlProxyInstance() method, as mentioned above, to close and dispose the current proxy and create a new one. However, this method will only be effective if a current background service was already up and running (and had created a proxy). Thus, the button press also calls the startSdlProxyService() method in MainActivity.java to start a SdlProxy background service if needed.

### Lockscreen

The MainActivity.java example includes code to manage the lockscreen. It uses a field to do so: actvityOnTop, which keeps track of whether or not the application is the top-most activity on the UI stack on the phone to know when to throw up the lockscreen.

This field is set within the onResume() and onPause() callbacks:

``` java
protected void onResume() {
     activityOnTop = true;
     ...
}
protected void onPause() {
     activityOnTop = false;
     super.onPause();
}

A method for returning the value is needed:

public boolean isActivityonTop() {
     return activityOnTop;
}
```
A method for returning the value is needed:
```java
public boolean isActivityonTop() {
     return activityOnTop;
}

Also, within onResume(), if the service is running and the app is currently connected to SDL®, the lockscreen should be up on the phone:

protected void onResume() {
     activityOnTop = true;

     //check if lockscreen should be up
     SDLService serviceInstance = SDLService.getInstance();

     if (serviceInstance != null) {
          if (serviceInstance.getLockScreenStatus() == true) {
               if(LockScreenActivity.getInstance() == null) {
                    Intent i = new Intent(this, LockScreenActivity.class);
                    i.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
                    i.addFlags(Intent.FLAG_ACTIVITY_NO_USER_ACTION);
                    startActivity(i);
               }
          }
     }

     super.onResume();
}
```
