# Overview
A wrapper for the Daydream controller that allows you 

## Dependencies
None.

# Usage
## Initial Setup
Import the plugins for each platform that you wish to support. TButt currently supports the following platforms:  

    Event       | Description
    ------------| ------------
    OnTouchUp   | Finger raised off touchpad.
    OnTouchDown | Finger placed on touchpad.
    OnClickButtonDown  | Touchpad click button pressed.
    OnClickButtonUp     | Touchpad click button released.
    OnAppButtonDown | App button pressed.
    OnAppButtonUp |  App button released.
    OnAppButtonLongPress | App button released after being held for more than a second. (adjust by changing `_longAppButtonPressTime`)
    OnAppButtonShortPress | App button released in less than a second. (adjust by changing `_longAppButtonPressTime`)

You'll see a "Turbo Button" dropdown on your menu bar after importing TButt to your project. Go to "Turbo Button -> Build Settings..." to set your target SDK.

# Reference
![TBEditorBuildSettings window](http://www.turbo-button.com/wiki/images/tbeditorbuildsettings_window.jpg)

## Platform Settings
Choose the platform you'd like to target from the dropdown.