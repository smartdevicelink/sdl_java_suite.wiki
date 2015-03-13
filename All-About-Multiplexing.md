# All About Multiplexing


Multiplexing allows SDL to use a single RFCOMM/SPP bluetooth channel for many different apps. This is extremely important due to the fact that different Android headsets have different limits to the amount of RFCOMM/SPP channels available.

Table of Contents
* How it works
* Upgrading your app


# How it Works

* Magic.

Well not really, but it is pretty cool. 

![Basic Interaction](http://i.imgur.com/vOOXUUs.png)

##Determining Where Packets Should Go

![How packets get to apps](http://i.imgur.com/9A9RRM4.png)
##How Legacy Mode Works

![How legacy mode works](http://i.imgur.com/Nu1WFC5.png)


# Upgrading your app

There are a few things you need to change to make multiplexing work. The main areas that need work will be:

1. SDL Broadcast Receiver
2. Sdl Router Service
3. SDL Service

## SDL Broadcast Receiver
Updates to the receiver are as follows:

If you already have a specific broadcast receiver for SDL, skip to step 2 in the instructions.

1. Create a new class that extends com.smartdevicelink.transport.SdlBroadcastReceiver. Skip to step 3.
2. Change your specific broadcast receiver for SDL's parent class to com.smartdevicelink.transport.SdlBroadcastReceiver.
3. Implement the abstract methods. Here is an example:
   ```Java
    public class SdlReceiver extends com.smartdevicelink.transport.SdlBroadcastReceiver {
	   private static final String TAG = "Sdl Receiver";

	   @Override
	   public Class defineLocalSdlRouterClass() {
		    return SdlRouterService.class; //Our local router service
	   }

	   @Override
	   public void onSdlEnabled(Context context) {
		    Log.e(TAG, "SDL Enabled");
		    Intent startIntent = new Intent(context, SdlService.class);
		    startIntent.putExtra(FORCE_TRANSPORT_CONNECTED, true);
		    context.startService(startIntent);
	   }

	    @Override
	    public void onSdlDisabled(Context context) {
		    Intent startIntent = new Intent(context, SdlService.class);
		    context.stopService(startIntent);	
	    }
    ```
4. Make sure if you overwrite onReceive that you call super.onReceive(), _**this is required.**_

5. Add the proper intent filters to your manifest.
```XML
        <receiver android:enabled="true" android:name=".SdlReceiver">
            <intent-filter>
                <action android:name="android.intent.action.BOOT_COMPLETED"/>
                <action android:name="android.bluetooth.device.action.ACL_CONNECTED"/>
                <action android:name="android.bluetooth.adapter.action.STATE_CHANGED"/>
                <action android:name="sdl.router.startservice"/>    
            </intent-filter>        
        </receiver>
```

In the above example it is assumed that most of the SDL proxy management will happen within a service. More on this in the SDL Service section.

## SDL Router Service
It is required that every app have their own implementation of the router service included in their project. However, it's a very simple process.

1. First you just need to create a new class "SdlRouterService.java" in your project. **_Please note it must be named this exactly!_** It doesn't need any extra code so it should just look something like this:
    ````Java
        package com.yourapppackage.sdl;
        
        public class SdlRouterService 
            extends com.smartdevicelink.transport.SdlRouterService {
        }
    ````
2. Add the service to your manifest with the following intent filters.
```XML
    <service android:name=".sdl.SdlRouterService" android:exported="true" />
```

##SDL Service
While the currently SDL library doesn't include a base service to extend upon, it is likely assumed that all/most of the SDL proxy management will happen in background service. The SDL services lifecycle should  start when the SDL broadcast receiver receives a callback for onSDLEnabled and ended when the onSDLDisabled is hit.