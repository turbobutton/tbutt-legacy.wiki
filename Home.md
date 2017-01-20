# Welcome!
Welcome to the TButt Wiki.

##Overview
TButt is [Turbo Button's](http://www.turbo-button.com) multiplatform VR framework for Unity. It is designed to simplify targeting different platforms out of a single project, or even to just make things easier when team members need to use different headsets during development.

## Features
### Universal Camera Rig
[`TBCameraRig`](TBCameraRig) will pull in the correct camera for your target platform at runtime, and apply settings to it so you only ever have to change camera settings in one place.

### Daydream Emulation
If you're developing for Daydream, run your input through `TBDaydreamController`(TBDaydreamController) to emulate the Daydream Controller's features with Oculus Touch or HTC Vive controllers in the editor. It will still use native input when running on-device.

## Unity Version Compatibility 
Platform    | Minimum Unity Version Requirement
    ------------| ------------
    Oculus Rift | Unity 5.4
    Steam VR    | Unity 5.4
    PSVR        | Unity 5.4
    Gear VR     | Unity 5.4
    Cardboard   | [Unity 5.4 GVR13](https://unity3d.com/partners/google/daydream) or Unity 5.6
    Daydream    | [Unity 5.4 GVR13](https://unity3d.com/partners/google/daydream) or Unity 5.6