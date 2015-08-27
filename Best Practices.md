### Best Practices###
### Button Management###

There is a variety of options for an application to utilize when it is active on smartdevicelink. After subscribing to the desired buttons, the application will be notified of button events (OnButtonEvent) and presses (OnButtonPress).

Each button press will have one of two modes: LONG or SHORT. This could be used for switching presets, saving a currently playing station or favorite to a preset, or even thumbing up or down a song.
Each button event will have one of two modes: BUTTONUP or BUTTONDOWN. For example, this could be used in conjunction with button press mode of LONG for fast forwarding through an audio stream.

For preset buttons that exist on a head unit, pre-populate those buttons with set features, for example, a user's favorite stations. If you cannot pre-populate those buttons with features, it is good to provide text-only feedback via an Alert that suggests the button is unused or a preset is not set.

On certain Head Units, buttons may not exist such as presets 7-0. You may want to check for the buttons available in the response of your RegisterAppInterface.

Certain head units also provide access to “soft buttons” on the display. These are top-level buttons that can be used to quickly access certain functions. Any quick functions that require single button press functionality can be added here, like bookmarking or rating something, providing a quick update or media controls play and seek forward/backward. You may want to check for the buttons available in the response of your RegisterAppInterface.

### Using the Display###

There are anywhere between two and four lines of text available to your application via the Show command. Generally, this display is used to convey the current state of your application; either what station is playing, artist/track being streamed, distance to location, or other relatively continuous updates on Lines 1 and 2. Other information which might be useful, but not pertinent to functionality are best included on Lines 3 and 4, if available.

### Registering your Application###

Once you send the registration message (if successful), you will receive a response with very important information about the system that you need to consider and add logic around. Within this response, you will learn important details about the system including items like the smartdevicelink version, HMI language (Display and Voice), DisplayType, button capabilities, etc.

For example, if you detect the system is in French and you support French, you will want to use the ChangeRegistration API to set yourself to French and then load only French commands and display strings. If you do not, the user will hear a language mismatch prompt informing them that your application might not work as they expect.

### Initializing your Application###
Within your initialization of code, your app is going to want to register voice recognition commands, subscribe to buttons, and set up the help prompt, among other things. When initializing, consider performing the following actions in order to speed up processing time and ease-of-use for the user:
1.	SetGlobalProperties to establish your application’s help and timeout prompts
2.	Send a Show command to update the display with a welcome or initialization message such as “Buffering…”
3.	Subscribe to buttons required for your application
4.	Register voice and menu commands using the AddCommand function.
5.	Perform any other initialization, including creation of choice sets.

*Note:* If your application streams audio, it is best to play audio immediately, for example a user's favorite station, last played content, or some other default. This may start immediately, and the display should be updated accordingly. It is best to perform this after button initialization.

### Command and ChoiceSet Management ###
While DeleteCommand and DeleteInteractionChoiceSet are supported RPCs, only use them when appropriate. Avoid deleting commands and ChoiceSets that will knowingly be used again.

### Vehicle Data ###
There are a number of vehicle data items, which are made available via the vehicle data APIs GetVehicleData and SubscribeVehicleData.
GetVehicleData will provide a point-in-time value for the vehicle data items being requested.
SubscribeVehicleData will provide an update to vehicle data every second, if and only if it has changed. For an element like vehicle speed, you may get an update each second, unless the speed is constant (as in cruise control) in which case the notification will not be send again. For items like PRNDL status, you may only receive this when it changes.
Some of the elements made available are:
* Speed
* Engine Speed (RPM)
* Fuel Level
* Fuel Economy
* Vehicle Location
* Odometer
* Fuel Level State
* Fuel Consumption
* External Temperature
* PRNDL State
* Tire Pressure

When designing an application to use vehicle data, it is important to note that each vehicle may have differing sets of data and not all data may be available for each vehicle line. Please check the vehicle data availability documentation per region for further information. If data is not available, it is recommended to inform the user that their vehicle does not have the appropriate availability of the data required for your application.

### Responding to User Input ###
As an application, you will want to respond to user input. To limit changes in modality, we highly recommend looking at the trigger source for input provided to your application, via either voice or menu. In instances where OnCommand indicates you've made a selection, and you want to use PerformInteraction, ensure the mode is the same. For example, if trigger source is MENU, you'll want to start your interaction with an interaction mode of MANUAL_ONLY. If trigger source is VR, you'll want to trigger your interaction as a BOTH or VOICE_ONLY.

### Alert vs PerformInteraction ###
Alerts are short informative messages that can simply be dismissed after a short period of time. They are similar to any push notification that you receive today on your smartphone.

The Alert API also has the ability to collect a quick response from the user through the use of SoftButtons. If your application requires the user to choose from multiple options (more than 2), you should use the PerformInteraction API.
PerformInteractions are dedicated one-time question and answer sessions that require a user’s response from a set of a few to many choices.

### Using ScrollableMessage ###
ScrollableMessage is a useful way to show and display text to a user. In some markets like Europe and Asia, ScrollableMessage can be used at any time, to show a message or other relevant information that would not fit on an Alert. It is important to note that in North America, ScrollableMessage is limited in use and cannot be used while the vehicle is in motion. Please be advised that you may find these messages are blocked from being shown in that region. To detect this condition, use the OnDriverDistraction notification on vehicles before showing the message, or if you detect ScrollableMessage is rejected due to driver distraction restrictions, simply use a Speak or another method to convey the information.

### PerformAudioPassThru ###
PerformAudioPassThru feeds you with audio data through the vehicle’s microphone.   The audio data could be used in cloud-based and on-line voice recognition to achieve dynamic and diversified user interaction, like POI search, information query. Or even record the voice when driver is singing. The audio data is in form of PCM, and its sampling rate, bit width, timeout can be set in the PerformAudioPassThru object per your requirement. The parameter muteAudio is used to define whether to mute current audio source during AudioPassThru session. When the PerformAudioPassThru is used for voice recognition, muteAudio must be set to true. If you want to mix the input audio from PerformAudioPassThru session with current audio source, e.g. a karaoke app recording both the user's voice and the background music, you can set muteAudio as false. Correspondingly, onAudioPassThru keeps you updated with the audio data transfer every 250ms. In addition, EndAudioPassThru enables you end the audio capture.

### Localization and handling language changes  ###
### Language	Code ###
* NA English	EN_US
* NA Spanish	ES_MX
* Brazilian Portuguese	PT_BR
* Canadian French	FR_CA
* UK English	EN_GB
* German	DE_DE
* EU French	FR_FR
* EU Spanish	ES_ES
* Italian	IT_IT
* EU Portuguese	PT_PT
* Russian	RU_RU
* Turkish	TR_TR
* Dutch	NL_NL
* Polish (GUI only)	PL_PL
* Swedish (GUI only)	SV_SE
* Aus English	EN_AU
* Chinese Mandarin	ZH_CN
* Taiwanese Mandarin	ZH_TW

### Dynamical Switching of Language ###
The best practice for your smartdevicelink integration is a dynamic switching of the Apps smartdevicelink language. The “RegisterAppInterface” RPC will report SDL’s language to you. If this language differs from the current language your App is set to, you should dynamically reload the strings in the language that SDL is set to. The driver is used to the language in his car, therefore you app should be aligned. To align the language the app has to unregister from SDL (“UnregisterAppInterface”) and reregister with the correct language. On iOS, this can be done as soon as you receive the “onRegisterAppInterface”. On Android this should be checked with the first “onHMIStatus” (as there is no “onRegisterAppInterface” on Android)

(Please note the “App TTSName” best practice when switching languages) (Please note the “Regional Language Switching” best practice if you just want to switch a regional language variant and not to a different language)
If this is not possible (for example because you load strings dynamically from your backend based on the user profile language setting) then you can keep your language. SDL will inform the user that the App’s language differs from SDL and that Voice commands will not work as expected. (Please note the “Regional Language Switching” best practice to minimize false notifications to the user.)

### Regional Language Switching ###
If your App only support’s one variant of English and not three different variants like SDL, your App should update the registration information (in this case you don’t have to re-register, because you don’t have to change the TTSName). To do this as, as soon as you got the information that SDL is set to another regional version of the language, you call the “ChangeRegistration” RPC call with the actual regional variant that SDL is set to. No other change has to be made. E.g., your app is set to “EN_US” and “RegisterAppInterface” reports a SDL language of “EN_GB”. You can just use “ChangeRegistration(EN_GB,EN_GB)” to update you language, because you don’t have to update the TTSName nor the VRSynonyms. On iOS, this can be done as soon as you receive the “onRegisterAppInterace”. On Android this should be checked with the first “onHMIStatus” (as there is no “onRegisterAppInterface” on Android)

### Languages with Regional Variants ###
* English	NA English	UK English	Aus English
* Spanish	NA Spanish	EU Spanish
* Portuguese	Brazilian Portuguese	EU Portuguese
* French	Canadian French	EU French

### App TTSName ###
SDLs Voice Engine will always pronounce the given data according to the language it is set to. Therefore, for example the App Name “Spotify” sounds like “Schpottifei” (which sounds very wrong), if the SDL language is set to German. To prevent that from happening and for the user to be able to correctly activate you app via voice, as well as for SDL to correctly pronounce you App Name you have to use the two parameters “TTSName” and “VRSynonyms” in “RegisterAppInterface”. Both fields have to be filled with a String that represents the pronunciation of you App name in the current language. If for example Spotify connects to a German SDL system it will fill “TTSName” and one value of “VRSynonyms” with the Value “Zppotifey”, because this string will be pronounced like “Spotify” in German and will sound correct. This is the only way to enable the user to start the app with the English pronunciation of Spotify and SDL will also call the app by using the correct pronunciation. This best practice has only to be followed if the App Name sounds wrong in the language the App switches to. If you don't have to change the TTSName/VRSynonyms string then you can just use the "Regional Language Switching" best practice.

### Persisted language ###
If your App language differs from your smartdevicelink language, the App should store this different language and use it the next time it registers with SDL. (This covers the use case that a user has his SDL system constantly set to a different language than is smartphone. If the app would not persist the language it would have to switch every time, which degrades the apps performance)

### Handling API rejections ###
Depending on the state of the system, or your application permissions, some of the messages you send to the vehicle may get rejected. It is important to understand why these are happening when they occur, so that you may present the proper information to the user. If a command you send is REJECTED, it is recommended to send it again, depending on the message. For example, if an AddCommand is rejected, you will need to send it again, to ensure your menu option or voice command is available on the system. If a request for Alert is REJECTED, it may mean the system is in a state in which your message cannot be played. You may want to try again after 15-30 seconds if the information is pertinent to the user.

### Dealing with permissions ###
The first time a user uses your application in-vehicle an update may need to be sent from SDL's cloud servers to the vehicle before you may access certain functions, such as vehicle data. In the event your application does not have the appropriate permissions, certain requests may return a DISALLOWED response. If you are sure Ford has granted this access to you, the application policy has not yet been downloaded. You may inform the user they need to wait for full functionality to become available.

If you are requesting vehicle data, but the customer has opted not to share this information with your application, you will receive a USER_DISALLOWED response. This means the customer did not grant you permissions to use a particular feature. You may inform them that the functionality your application offers needs their consent, and that they can approve the use in the Mobile Applications menu, under Settings. For example, "<insert function> will not be available until you enable <appName>'s access to <Vehicle information, Location information, Driving Characteristics, Push notifications>. While not driving, please enable this feature in the mobile app's settings menu."

### System’s Language Change Event ###
In the event a system-wide language change occurs and your application has added voice commands, you must first unregister yourself. Then, you must re-register and re-load your voice commands. If you support the new language that the system is set to, you must also change the language parameters in the RegisterAppInterface request.

### Bluetooth Connection for Android ###
While Android™ devices connect over Bluetooth®; this adds both additional functionality and complexity as described below:

Your application is expected to detect a Bluetooth connection to smartdevicelink, and it should start/stop the SDL service on Bluetooth connection/disconnection. The following procedure should be used to ensure proper connection/disconnection with the smartdevicelink service on Bluetooth.

### Bluetooth Device Connected ###
To ensure your Bluetooth device is connected, first a broadcast receiver needs to check and see if the service/proxy is null or (if not null) not connected to anything. Only then should your application start the service/proxy. This is because you can still receive ACL_CONNECT intents from other devices while you are connected to SDL®. A delayed runnable has been added that runs several minutes after the service is started. This checks if the proxy has actually connected to anything. If not, it disposes of the proxy and stops the service.

### Bluetooth Device Disconnected ###
To ensure your Bluetooth device is disconnected, a delayed runnable runs after a second or two. The runnable will check to see first, if the proxy is null, and (if not null). Second, to see if proxy.getIsConnected() is False. If either of those is true, then the smartdevicelink connection has been disconnected and the proxy should be disposed of and the service stopped. Again, this is to make sure that a particular ACL_DISCONNECT is actually for the smartdevicelink connection.

### Handler for OnProxyClosed event ###
When using a Handler for OnProxyClosed event the app only needs to reset any app specific state variables you may have. This is because the Android SDK will automatically recycle the proxy for you on appropriate disconnects, and the broadcast receiver will handle stopping/starting the service and the proxy when Bluetooth is disabled.

### Other Android™ Complexities ###
When a Bluetooth disconnect occurs the proxy will always notify the app via an onProxyClosed notification. Unfortunately, the timing for this notification is not consistent across all devices. This problem can be avoided if the app listens for an ACL_DISCONNECT and treats it as an onProxyClosed (dispose and recreate the proxy by calling the reset function, take off the lockscreen, etc.). Tester applications in the SDK are examples on how this can be accomplished.

### iOS ###

### Adding the necessary protocols for MultiApp Support in iOS ###
It necessary for all iOS apps to add the following new protocols into their project settings.

If you haven't done so already, in your app capabilities add External accessory communication as a supported background mode, then in your app's property list add the UISupportedExternalAccessoryProtocols ("Supported external accessory protocols" if you're not viewing raw values in your plist) array and add the following strings to the array.

```xml
<key>UISupportedExternalAccessoryProtocols</key>
<array>
        <string>com.ford.sync.prot0</string>
        <string>com.smartdevicelink.prot0</string>
        <string>com.smartdevicelink.prot1</string>
        <string>com.smartdevicelink.prot2</string>
        <string>com.smartdevicelink.prot3</string>
        <string>com.smartdevicelink.prot4</string>
        <string>com.smartdevicelink.prot5</string>
        <string>com.smartdevicelink.prot6</string>
        <string>com.smartdevicelink.prot7</string>
        <string>com.smartdevicelink.prot8</string>
        <string>com.smartdevicelink.prot9</string>
        <string>com.smartdevicelink.prot10</string>
        <string>com.smartdevicelink.prot11</string>
        <string>com.smartdevicelink.prot12</string>
        <string>com.smartdevicelink.prot13</string>
        <string>com.smartdevicelink.prot14</string>
        <string>com.smartdevicelink.prot15</string>
        <string>com.smartdevicelink.prot16</string>
        <string>com.smartdevicelink.prot17</string>
        <string>com.smartdevicelink.prot18</string>
        <string>com.smartdevicelink.prot19</string>
        <string>com.smartdevicelink.prot20</string>
        <string>com.smartdevicelink.prot21</string>
        <string>com.smartdevicelink.prot22</string>
        <string>com.smartdevicelink.prot23</string>
        <string>com.smartdevicelink.prot24</string>
        <string>com.smartdevicelink.prot25</string>
        <string>com.smartdevicelink.prot26</string>
        <string>com.smartdevicelink.prot27</string>
        <string>com.smartdevicelink.prot28</string>
        <string>com.smartdevicelink.prot29</string>
</array>
```
### Dealing with dialogs in your app ###

If your app has dialogs to notify or interact with the user please review, driver distraction rules and lock screen rules for connecting your app to a vehicle. Dialogs include but are not limited to network status notifications, new content download inquiries, payment confirmation, settings requirements, etc. To limit users from operating their phones while driving, we recommend that you move dialogs from the phone screen to the vehicle screen via Alert API or Show API. Another option is to disable dialogs if they are not necessary while the user is driving.
