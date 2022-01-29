If you don't want to use the built-in lighting effects you have to adjust the engine options. 

### Light Options
|Property| Info|
|---|---|
| doAO | Whether or not to calculate and display ambient occlusion. |
| doSunLight | Whether or not to calculate and display sun light. |
| doRGBLight | Whether or not to calculate and display rgb light.  |
| autoRGBLight | Whether or not to auto calculate RGB light propagation and rebuild chunks. |
| autoSunLight | Whether or not to auto calculate Sun light propagation and rebuild chunks. |

Either first set the properties at the start of the program or call **reInit** from the main engine with the options.

By default, all options are set to true.

