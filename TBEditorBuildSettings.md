# Overview
An editor window for switching between different platform SDKs. Generates scripting defines that are used across TButt.

## Dependencies
None.

# Usage
## Initial Setup
1. Import the plugins for each platform that you wish to support. TButt currently supports the following platforms:  

    Platform    | SDK / Plugin
    ------------| ------------
    Oculus Rift | [Oculus Utilities for Unity](https://developer3.oculus.com/downloads/)
    Steam VR    | [Steam VR Plugin](https://www.assetstore.unity3d.com/en/#!/content/32647)
    PSVR        | Must have Unity PS4 module installed
    Gear VR     | [Oculus Utilities for Unity](https://developer3.oculus.com/downloads/)
    Cardboard   | [Google VR SDK for Unity](https://github.com/googlevr/gvr-unity-sdk/)
    Daydream    |  [Google VR SDK for Unity](https://github.com/googlevr/gvr-unity-sdk/)

2. You'll see a new "Turbo Button" dropdown on your menu bar. Go to "Turbo Button -> Build Settings..." to set your target platform.

## Scripting Defines
If you want to add your own platform-specific code, you can take advantage of the scripting defines created for each platform in the Build Settings menu.

| Platform         | Platform         
 ----------------- | --------------- | 
| Oculus Rift      | `RIFT`          |
| Steam VR (Vive)  | `STEAM_VR`      |
| PlayStation VR   | `MORPHEUS`      |
| Gear VR          | `GEAR_VR`       |
| Daydream         | `DAYDREAM`      |
| Cardboard        | `CARDBOARD`     |

If you are using Daydream with Rift or Vive emulation, then your definitions are `FAKE DAYDREAM` and either `RIFT` or `STEAM_VR`.

Example:
```
#if RIFT
Debug.Log("This will only execute on Rift.");
#elif DAYDREAM || GEAR_VR
Debug.Log("This will only execute on Daydream and Gear VR.");
#elif FAKE_DAYDREAM && STEAM_VR
Debug.Log("This will only execute when emulating Daydream with Steam VR.
#endif
```