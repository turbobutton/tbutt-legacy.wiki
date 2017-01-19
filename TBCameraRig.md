### TBCenter
`TBCenter` is a transform that gets created at runtime and parented to the camera so that it matches the rotation and position of the player's head on every platform. If you have things that you normally keep parented to the camera prefabs that come with each SDK, parent them to `TBCenter` at runtime instead.

Example usage:
```
void Start()
{
     transform.SetParent(TBCameraRig.instance.GetTBCenter());
}
```


