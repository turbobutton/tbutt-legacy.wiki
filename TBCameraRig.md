### TBCenter
`TBCenter` is a transform that gets created at runtime and parented to the camera so that it matches the rotation and position of the player's head on every platform. If you have things that you normally keep parented to the camera prefabs that come with each SDK, parent them to `TBCenter` at runtime instead.

Example usage:
```
void Start()
{
     transform.SetParent(TBCameraRig.instance.GetTBCenter());
}
```

### TBScreenshotCamera
`TBScreenshotCamera` is an optional editor tool that simplifies the creation of 2D screenshots by spawning a 2D camera that matches the settings of `TBCameraRig`.
#### Setup
* Place the `TBScreenshotCamera` prefab anywhere in your scene  
or
* Drag the `TBScreenshotCamera` into the "ScreenshotCamera" field in `TBCameraRig`'s inspector

#### Usage
In play mode, select `TBScreenshotCamera` in the hierarchy or click the button in `TBCameraRig`'s inspector. Click the "Enable Screenshot Camera" in the inspector to turn on the screenshot camera.