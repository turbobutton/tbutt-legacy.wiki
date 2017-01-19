If you want to add your own platform-specific code, you can take advantage of the scripting defines created in the Build Settings menu.

The definitions are:
* RIFT
* GEAR_VR
* DAYDREAM
* STEAM_VR
* MORPHEUS
* CARDBOARD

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
`     #if RIFT`
`     Debug.Log("This will only execute on Rift.");`
     `#elif DAYDREAM || GEAR_VR`
     `Debug.Log("This will only execute on Daydream and Gear VR.");`
     `#elif FAKE_DAYDREAM && STEAM_VR`
     `Debug.Log("This will only execute when emulating Daydream with Steam VR.`
     `#endif`