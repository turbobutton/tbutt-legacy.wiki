If you want to add your own platform-specific code, you can take advantage of the scripting defines created in the Build Settings menu.

The definitions are:
* RIFT
* GEAR_VR
* DAYDREAM
* STEAM_VR
* MORPHEUS
* CARDBOARD

|                  | ASCII                        | HTML              |
 ----------------- | ---------------------------- | ------------------
| Single backticks | `'Isn't this fun?'`            | 'Isn't this fun?' |
| Quotes           | `"Isn't this fun?"`            | "Isn't this fun?" |
| Dashes           | `-- is en-dash, --- is em-dash` | -- is en-dash, --- is em-dash |

If you are using Daydream with Rift or Vive emulation, then your definitions are "FAKE DAYDREAM" and either "RIFT" or "STEAM_VR".

Example:
`     #if RIFT`
`     Debug.Log("This will only execute on Rift.");`
     `#elif DAYDREAM || GEAR_VR`
     `Debug.Log("This will only execute on Daydream and Gear VR.");`
     `#elif FAKE_DAYDREAM && STEAM_VR`
     `Debug.Log("This will only execute when emulating Daydream with Steam VR.`
     `#endif`