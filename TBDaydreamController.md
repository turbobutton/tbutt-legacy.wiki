# Overview
A wrapper for the Daydream controller that allows you to emulate it with Oculus Touch or Steam VR (Vive) controllers in the editor or in PC builds.

## Dependencies
Platform must be set using [`TBEditorBuildSettings`](TBEditorBuildSettings) tool.

# Usage
## Replacing GvrController References
Anywhere in your project that you would reference Google's `GvrController` class should be swapped out with a reference to `TBDaydreamController`. See the reference section below for a list of equivalent functions.

# Reference
## Movement Functions

Function | GvrController Equivalent 
    ------------| ------------
    OnTouchUp   | Finger raised off touchpad.
    OnTouchDown | Finger placed on touchpad.
    OnClickButtonDown  | Touchpad click button pressed.
    OnClickButtonUp     | Touchpad click button released.
    OnAppButtonDown | App button pressed.
    OnAppButtonUp |  App button released.
    OnAppButtonLongPress | App button released after being held for more than a second. (adjust by changing `_longAppButtonPressTime`)
    OnAppButtonShortPress | App button released in less than a second. (adjust by changing `_longAppButtonPressTime`)

## Events
You can interface with `TBDaydreamController` using events instead of checking button states in an update loop, if you prefer:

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