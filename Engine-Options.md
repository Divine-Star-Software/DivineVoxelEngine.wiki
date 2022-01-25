When your first initialize or re-initialize the engine you can pass it several options as an object. 

For the main thread, the options are:

### Pre Scene Creation
| Property | Info |
| --- | --- |
| textureOptions | An object that must have a width and height property. It defines the texture width and height for the voxels. |

### After Scene Creation
| Property | Info |
| --- | --- |
| scene | The babyon.Js scene. |