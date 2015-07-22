###Best Practices###
###Button Management###

There is a variety of options for an application to utilize when it is active on smartdevicelink. After subscribing to the desired buttons, the application will be notified of button events (OnButtonEvent) and presses (OnButtonPress).

Each button press will have one of two modes: LONG or SHORT. This could be used for switching presets, saving a currently playing station or favorite to a preset, or even thumbing up or down a song.
Each button event will have one of two modes: BUTTONUP or BUTTONDOWN. For example, this could be used in conjunction with button press mode of LONG for fast forwarding through an audio stream.

For preset buttons that exist on a head unit, pre-populate those buttons with set features, for example, a user's favorite stations. If you cannot pre-populate those buttons with features, it is good to provide text-only feedback via an Alert that suggests the button is unused or a preset is not set.

On certain Head Units, buttons may not exist such as presets 7-0. You may want to check for the buttons available in the response of your RegisterAppInterface.

Certain head units also provide access to “soft buttons” on the display. These are top-level buttons that can be used to quickly access certain functions. Any quick functions that require single button press functionality can be added here, like bookmarking or rating something, providing a quick update or media controls play and seek forward/backward. You may want to check for the buttons available in the response of your RegisterAppInterface.

###Using the Display###

There are anywhere between two and four lines of text available to your application via the Show command. Generally, this display is used to convey the current state of your application; either what station is playing, artist/track being streamed, distance to location, or other relatively continuous updates on Lines 1 and 2. Other information which might be useful, but not pertinent to functionality are best included on Lines 3 and 4, if available.
