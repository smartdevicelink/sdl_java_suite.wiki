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
```
A method for returning the value is needed:
```java
public boolean isActivityonTop() {
     return activityOnTop;
}
```
A method for returning the value is needed:
```java
public boolean isActivityonTop() {
     return activityOnTop;
}
```
Also, within onResume(), if the service is running and the app is currently connected to SDL®, the lockscreen should be up on the phone:
```java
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
### SdlReceiver.java
The Android™ implementation of the SdlProxy relies heavily on the OS's Bluetooth intents. When the phone is connected to SDL®, the app needs to create a SdlProxy, which publishes an SDP record for SDL® to connect to. As mentioned previously, a SdlProxy cannot be re-used. When a disconnect between the app and SDL® occurs, the current proxy must be disposed of and a new one created.

SdlReceiver.java extends a Broadcast receiver that listens for the following Android™ OS Bluetooth intents:
1.	BluetoothAdapter.ACTION_STATE_CHANGED
2.	BluetoothAdapter.ACTION_ACL_CONNECTED
3.	BluetoothAdapter.ACTION_ACL_DISCONNECTED

Listening for ACTION_STATE_CHANGE functions as an extra check to stop service and dispose the SdlProxy when BT is turned off on the mobile device:
```java
else if (intent.getAction().equals(BluetoothAdapter.ACTION_STATE_CHANGED)) {
     if ((intent.getIntExtra(BluetoothAdapter.EXTRA_STATE, -1) == (BluetoothAdapter.STATE_TURNING_OFF))) {
          SDLService serviceInstance = SdlService.getInstance();

          if (serviceInstance != null) {
               Intent stopIntent = new Intent(context, SDLService.class);
               stopIntent.putExtras(intent);
               context.stopService(stopIntent);
          }
     }
}
```
Listening for ACTION_ACL_CONNECTED triggers the app to start the background service and create a SdlProxy when the mobile device connects to SDL:

``` java
//  Start the SDLService on BT connection
if  (intent.getAction().compareTo(BluetoothDevice.ACTION_ACL_CONNECTED) == 0) {
             Smartdevicelinkaplication app = Smartdevicelinkaplication.getInstance();
              if (app !=null ) {
                         app.startSdlProxyService();
               }
    }
```
  Listening for ACTION_ACL_DISCONNECTED triggers the app to stop the background service and dispose the current SdlProxy when the mobile device disconnects from SDL:  
  ```java
  else if (intent.getAction().equals(BluetoothDevice.ACTION_ACL_DISCONNECTED)) {
     if (bluetoothDevice.getName().contains("SDL")) {
          SDLService serviceInstance = SDLService.getInstance();

          if (serviceInstance != null) {
               Intent stopIntent = new Intent(context, SDLService.class);
               stopIntent.putExtras(intent);
               context.stopService(stopIntent);
          }
     }
}
```
Additionally, SdlReceiver.java also listens for the following OS intents:
1.	android.media.AudioManager.ACTION_AUDIO_BECOMING_NOISY
2.	Intent.ACTION_BOOT_COMPLETED

Listening for ACTION_BOOT_COMPLETED enables the app to start the background service after the phone turns on so the app appears in the menu without having to start it on the phone.

Listening for ACTION_AUDIO_BECOMING_NOISY enables a media app to stop or pause audio as quickly as possible when the phone is about to disconnect from SDL®. This intent is received much sooner than ACL_DISCONNECTED, so it helps to avoid the transfer of audio from the vehicle speaker's to the mobile device's speakers.

###SdlService.java
Bringing in IProxyListenerALM

Implement IProxyListener in whichever file you want to be able to send RPCs to and from SDL®. In the HelloSmartDeviceLink example, this happens in SdlService.java:

public class SdlService extends Service implements IProxyListenerALM {

Import the SDLProxyAndroid.jar objects by hovering over IProxyListenerBase and clicking on the following "quick fix":

•	import "IProxyListenerALM" (com.smartdevicelink.sdl.proxy)
Add the new unimplemented methods by hovering on SDLService and clicking on the following "quick fix":

•	Add unimplemented methods

Class variables used in the example:
```java
// variable used to increment correlation ID for every request sent to SDL
public int autoIncCorrId = 0;

// variable to contain the current state of the service
private static SDLService instance = null;

//variable to contain the current state of the main UI Activity
private MainActivity currentUIActivity;

//variable to access the BluetoothAdapter
private BluetoothAdapter mBtAdapter;

//variable to create and call functions of the SdlProxy
private SdlProxyALM proxy = null;

//variable that keeps track of whether SDL is sending driver distractions

//(older versions of SDL will not send this notification)
private boolean driverdistrationNotif = false;

//variable to contain the current state of the lockscreen
private boolean lockscreenUP = false;
```

###Creating your SDLProxy: startProxy()
In the example implementation, to keep it straightforward, when the service is created, the proxy is started and when the proxy should be disposed of (without re-creation), the service is stopped. If there is an error creating the proxy, the service self-stops.

With this in mind, the SDLProxy is created in the onStartCommand() method of the service. Before creation, it first checks that the Bluetooth adapter is available and that it is enabled. It returns START_STICKY since this mode is used when services will be explicitly started and stopped to run for arbitrary periods of time.
```java
public int onStartCommand(Intent intent, int flags, int startId) {
     if (intent != null) {
          mBtAdapter = BluetoothAdapter.getDefaultAdapter();

          if (mBtAdapter != null) {
               if (mBtAdapter.isEnabled()) {
                    startProxy();
               }
          }
     }

     if (MainActivity.getInstance() != null) {
          setCurrentActivity(MainActivity.getInstance());
     }
     return START_STICKY;
}
```
When you create the proxy, you also specify registration parameters. These parameters include the string SDL® will use to populate the mobile apps' menu and voice command to start the app on SDL® = "Hello smartdevicelinkLink" in this example. Also, this app registers as a media app, so that Boolean field is set to "true".
```java
public void startProxy() {
     if (proxy == null) {
          try {
               proxy = new SdlProxyALM(this, "Hello smartdevicelinkLink", true);
          } catch (SdlException e) {
               e.printStackTrace();

               //error creating proxy, returned proxy = null
               if (proxy == null) {
                    stopSelf();
               }
          }
     }
}
```
### Disposing your SDLProxy: disposeSdlProxy()
Disposing the proxy is completed by a simple call to proxy.dispose(). At this time, it is good practice to set the proxy variable to null in case any other methods are attempting to use it, as well as, clearing the lockscreen if it is currently up on the device.
```java
public void disposeSdlProxy() {
     if (proxy != null) {
          try {
               proxy.dispose();
          } catch (SdlException e) {
               e.printStackTrace();
          }

          proxy = null;
          clearlockscreen();
     }
}
```
#### onDestroy()
In case the service crashes or is shutdown by the OS, within onDestroy() of the service, you should dispose the current proxy correctly and clear the lockscreen. Otherwise, SDL® will issue an error that it lost connection with the app if the connection fails without proper disconnection.
```java
public void onDestroy() {
     disposeSdlProxy();
     clearlockscreen();
     instance = null;
     super.onDestroy();
}
```
#### onProxyClosed()
onProxyClosed() is called whenever the proxy detects some disconnect in the connection, whether initiated by the app, by SDL®, or by the device’s Bluetooth® connection. As long as the exception does not equal Sdl_PROXY_CYCLED or BLUETOOTH_DISABLED, the proxy would be reset for the exception SDL_PROXY_DISPOSED.
```java
public void onProxyClosed(String info, Exception e) {
     clearlockscreen();

     if((((SDLException) e).getSdlExceptionCause() != SDLExceptionCause.SDL_PROXY_CYCLED)) {
          if (((SDLException) e).getSdlExceptionCause() != SDLExceptionCause.BLUETOOTH_DISABLED) {
               reset();
          }
     }
}
```
#### reset()
This method makes it easier to reset the proxy from another activity or method. If the current proxy is not null, call resetProxy(), otherwise call startProxy(). Regardless, the final outcome of calling this method should be a new proxy, broadcasting an app registration that can be found by SDL.
```java
if (proxy != null) {
     try {
          proxy.resetProxy();
     } catch (SdlException e1) {
          e1.printStackTrace();

          //something goes wrong, & the proxy returns as null, stop the service.
          //do not want a running service with a null proxy
          if (proxy == null){
               stopSelf();
          }
     }
} else {
     startProxy();
}
```
####onOnHMIStatus()
This is where you should control your application with SDL® various HMI Statuses. When you receive the first HMI_FULL, you should initialize your app on SDL® by subscribing to buttons, registering addcommands, sending an initial show or speak command, etc.

This example checks that the lockscreen is up on HMI_FULL, BACKGROUND, and LIMITED per the driver distraction guidelines. However, if SDL® is sending the onDriverDistraction notification, the lockscreen does not have to be up when the vehicle is moving under 5 mph. Older versions of SDL® do not provide this notification, so it cannot solely be relied upon.

```java
switch(notification.getAudioStreamingState()) {
     case AUDIBLE:
          //play audio if applicable
          break;
     case NOT_AUDIBLE:
          //pause/stop/mute audio if applicable
          break;
     default:
          return;
}


switch(notification.getHmiLevel()) {
     case HMI_FULL:
          if (driverdistrationNotif == false) {
               showLockScreen();
          }
          if(notification.getFirstRun()) {
               //setup app on SDL
               //send welcome message if applicable
               try {
                    proxy.show("this is the first", "show command", TextAlignment.CENTERED, ++autoIncCorrId);
               } catch (SdlException e) {
                    DebugTool.logError("Failed to send Show", e);
               }
               //send addcommand
               //subscribe to buttons
               subButtons();

               if (MainActivity.getInstance() != null) {
                    setCurrentActivity(MainActivity.getInstance());
               } else {
                    try {
                         proxy.show("SdlProxy is", "Alive", TextAlignment.CENTERED, ++autoIncCorrId);
                    } catch (SdlException e) {
                         DebugTool.logError("Failed to send Show", e);
                    }
               }
          break;
     case HMI_LIMITED:
          if (driverdistrationNotif == false) {
               showLockScreen();
          }
          break;
     case HMI_BACKGROUND:
          if (driverdistrationNotif == false) {
               showLockScreen();
          }
          break;
     case HMI_NONE:
          if (driverdistrationNotif == false) {
            clearlockscreen();
          }
          break;
     default:
          return;
}
```

####showLockScreen()
This method is used to ensure the lockscreen is up. The lockscreen activity is only launched if the main app activity is currently the top application to avoid the lockscreen popping-up as the top activity over other applications. It is up to the app developer to decide whether or not to follow this model. An alternative suggestion is to only make the lock screen the top activity when the first HMI_FULL is received
```java
public void showLockScreen() {
     //only throw up lockscreen if main activity is currently on top
     //else, wait until onResume() to throw lockscreen so it doesn't
     //pop-up while a user is using another app on the phone
     if(currentUIActivity != null) {
          if(currentUIActivity.isActivityonTop() == true) {
               if(LockScreenActivity.getInstance() == null) {
                    Intent i = new Intent(this, LockScreenActivity.class);
                    i.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
                    i.addFlags(Intent.FLAG_ACTIVITY_NO_USER_ACTION);
                    startActivity(i);
               }
          }
     }

     lockscreenUP = true;
}
```
####clearLockScreen()

Shutdown the lockscreen activity:
```java
private void clearlockscreen() {
     if(LockScreenActivity.getInstance() != null) {
          LockScreenActivity.getInstance().exit();
     }

     lockscreenUP = false;
}
```
###Subscribe to Buttons
You must subscribe to buttons in order to receive notifications that one was pressed:
```java
public void subButtons() {
     try {
          proxy.subscribeButton(ButtonName.OK, autoIncCorrId++);
          proxy.subscribeButton(ButtonName.SEEKLEFT, autoIncCorrId++);
          proxy.subscribeButton(ButtonName.SEEKRIGHT, autoIncCorrId++);
          proxy.subscribeButton(ButtonName.TUNEUP, autoIncCorrId++);
          proxy.subscribeButton(ButtonName.TUNEDOWN, autoIncCorrId++);
          proxy.subscribeButton(ButtonName.PRESET_1, autoIncCorrId++);
          ...etc...
     } catch (Sdl
     Exception e) {
     }
}
```
###onOnDriverDistraction
This notification is not available in older versions of SDL®, so it cannot be solely relied upon. However, if an app desires to clear the lockscreen when the vehicle is moving under 5 mph (such as when parked), it can respond to this notification.
```java
public void onOnDriverDistraction(OnDriverDistraction notification) {
     driverdistrationNotif = true;

     if (notification.getState() == DriverDistractionState.DD_OFF) {
          Log.i(TAG,"clear lock, DD_OFF");
          clearlockscreen();
     } else {
          Log.i(TAG,"show lockscreen, DD_ON");
          showLockScreen();
     }
}
```
###onBind()
Finally, since this service is not bound to any activity, return null in the required onBind() method.
```java
@Override
public IBinder onBind(Intent intent) {
     return null;
}
```
###LockScreenActivity.java
If you include button such as "Reset SDL® Connection" or "Disconnect," this file offers an example.

When the button is pressed, you should revert back to the main activity, reset the SDLProxy, and exit the lockscreen activity to clear it.

The example sends an Intent to start the Main activity:
```java
if(MainActivity.getInstance() == null) {
     Intent i = new Intent(getBaseContext(), MainActivity.class);
     i.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
     getApplication().startActivity(i);
}

Then it requests a proxy reset:

SDLService serviceInstance = SDLService.getInstance();
if (serviceInstance != null) {
     SdlProxyALM proxyInstance = serviceInstance.getProxy();
     if(proxyInstance != null) {
          serviceInstance.reset();
     } else {
          serviceInstance.startProxy();
     }
}
```
####Building your Application

You will need to launch your application through Eclipse by selecting Run > Debug > Android™ Application.

Once the application is running on the device, you will want to launch the application on SDL®.

####Bluetooth Connection Updates for Android
Your application is expected to detect a Bluetooth connection to SDL®, and it should start/stop the smartdevicelink service on Bluetooth connection/disconnection. The following updates should be used to ensure proper connection/disconnection with the SDL service on Bluetooth.
###Bluetooth Device Connected
To ensure your Bluetooth device is connected, first a broadcast receiver needs to check and see if the service/proxy is null or (if not null) not connected to anything. Only then should your application start the service/proxy. This is because you can still receive ACL_CONNECT intents from other devices while you are connected to SDL®. A delayed runnable has been added that runs several minutes after the service is started. This checks if the proxy has actually connected to anything. If not, it disposes of the proxy and stops the service.
###Bluetooth Device Disconnected
To ensure your Bluetooth device is disconnected, a delayed runnable runs after a second or two. The runnable will check to see first, if the proxy is null, and (if not null). Second, to see if proxy.getIsConnected() is False. If either of those is true, then the SDL® connection has been disconnected and the proxy should be disposed of and the service stopped. Again, this is to make sure that a particular ACL_DISCONNECT is actually for the SDL® connection
###Handler for OnProxyClosed event
When using a Handler for OnProxyClosed event the app only needs to reset any app specific state variables you may have. This is because the Android SDK will automatically recycle the proxy for you on appropriate disconnects, and the broadcast receiver will handle stopping/starting the service and the proxy when Bluetooth is disabled.


This is a special temporary case to avoid a bug in the proxy. It will be fixed in a future version. There is a race condition issue in the current version of the smartdevicelink SDK for Android that can occur if the application attempts to shut down the SDL service on Bluetooth disconnect. The smartdevicelink proxy will also attempt to recycle the connection at the same time. As a temporary solution, when an application detects a Bluetooth disconnect it waits five seconds before trying to shut down the smartdevicelink service. After the five seconds it double checks to make sure the Bluetooth connection has not been reestablished during that delay time. This is to avoid shutting everything down in case of a brief disconnection. 
