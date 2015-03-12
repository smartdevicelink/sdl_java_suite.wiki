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
code

4. Make sure if you overwrite onReceive that you call super.onReceive(), this is required.