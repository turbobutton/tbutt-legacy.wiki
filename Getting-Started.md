## Unity Version Compatibility 
Platform    | Minimum Unity Version Requirement
    ------------| ------------
    Oculus Rift | Unity 5.4
    Steam VR    | Unity 5.4
    PSVR        | Unity 5.4
    Gear VR     | Unity 5.4
    Cardboard   | [Unity 5.4 GVR13](https://unity3d.com/partners/google/daydream) or Unity 5.6
    Daydream    | [Unity 5.4 GVR13](https://unity3d.com/partners/google/daydream) or Unity 5.6

## First Time Setup
1. Import the TButt unitypackage into your project. The TButt folder must live in the root of your Assets folder.
2. Import SDKs for any platforms you wish to support, as outlined in [`TBEditorBuildSettings`](TBEditorBuildSettings).
3. On your menu bar, click "Turbo Button" and then "Build Settings..." on the dropdown that appears.
4. Pick a target platform and save settings.

After this setup, you can start using as many TButt features as you want.

## Recommended Next Steps
### Setup `TBCameraRig`
Use the [`TBCameraRig`](TBCameraRig) in place of whatever camera you were using to automatically change cameras when you change target platforms. See the [reference](TBCameraRig) for more info.