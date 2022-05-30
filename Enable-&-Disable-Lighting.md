If you don't want to use the built-in lighting effects you have to adjust the engine options. 

### Light Options
|Property| Type| Info|
|---|---|---|
| `doAO` | boolean | Whether or not to calculate and display ambient occlusion. |
| `doSunLight` | boolean | Whether or not to calculate and display sunlight. |
| `doRGBLight` | boolean | Whether or not to calculate and display RGB light.  |
| `autoRGBLight` | boolean | Whether or not to auto calculate RGB light propagation and rebuild chunks. |
| `autoSunLight` | boolean | Whether or not to auto calculate Sunlight propagation and rebuild chunks. |

Either first set the properties at the start of the program or call **reInit** from the main engine with the options.

By default, all options are set to true.

### Warning

You should probably not switch these settings on or off if you are saving the world's data. This could break a lot of things because it changes what is stored and calculated. This only applies however if you are using the default shaders and materials. 


