# Overview
A wrapper for the Daydream controller that allows you to emulate it with Oculus Touch or Steam VR (Vive) controllers in the editor or in PC builds.

## Dependencies
Platform must be set using [`TBEditorBuildSettings`](TBEditorBuildSettings) tool.

# Usage
## Replacing GvrController References
Anywhere in your project that you would reference a function in Google's `GvrController` class should be swapped out with a reference to a function in `TBDaydreamController`.

# Reference
## Input Functions
Check if buttons are being pressed by passing a `TBAVRInputType` (`ClickButton`, `AppButton`, or `Touchpad`) through the following button functions:

    Function       | Description
    ------------| ------------
    `bool GetButtonDown(TBAVRInputType inputType)` | Returns true if the provided input type was pressed / touched.
    `bool GetButtonUp(TBAVRInputType inputType)` | Returns true if the provided input type was released.
    `bool GetButton(TBAVRInputType inputType)`  | Returns true if the provided input type is being pressed / touched.

> **Note:** TButt treats the touchpad and click button as separate buttons. For example:  
`GetButtonDown(TBAVRInputType.Touchpad)` will return true the frame that the touchpad was touched.  
`GetButtonDown(TBAVRInputType.ClickButton)` will return true the frame that the touchpad's click button was pressed.

The controller's tracking data can be accessed with the following functions:

    Function                              | Description
    --------------------------------------| ------------
    `Quaternion GetRotation()`    | Replaces `GvrController.Orientation`. (if using Vive / Touch, this is rotation multipled by the calibration offset)
    `Quaternion GetRawRotation()` | Same as "GetRotation()" on Native Daydream, but returns raw controller rotation on Vive / Touch in case you need to access it for some reason.
    `Vector3 GetGyro()`  | Replaces `GvrController.Gyro`.
    `Vector3 GetAcceleration()`  | Replaces `GvrController.Accel`.

## Events
You can interface with `TBDaydreamController` using events instead of checking button states in an update loop, if you prefer. Subscribe to them through `TBDaydreamController.instance`.

    Event                    | Description
    -------------------------| ------------
    `OnTouchUp`              | Finger was raised off touchpad.
    `OnTouchDown`            | Finger was placed on touchpad.
    `OnClickButtonDown`      | Touchpad click button was pressed.
    `OnClickButtonUp`        | Touchpad click button was released.
    `OnAppButtonDown`        | App button was pressed.
    `OnAppButtonUp`          | App button was released.
    `OnAppButtonLongPress`   | App button was released after being held for more than a second. (adjust by changing `_longAppButtonPressTime`)
    `OnAppButtonShortPress`  | App button was released in less than a second. (adjust by changing `_longAppButtonPressTime`)

