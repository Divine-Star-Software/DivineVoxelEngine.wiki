Here is an example of registering a texture with variations and animations: 
```ts
import { DVER } from "divine-voxel-engien/dist/Render/DivineVoxelEngineRender";
DVER.textures.defineDefaultTexturePath("assets/textures");
DVER.textures.registerTexture([
  {
   type: "#dve_solid",
   id: "debug",
   frames: 0,
   variations: {
    top: { frames: 0 },
    bottom: { frames: 0 },
    north: { frames: 0 },
    south: { frames: 0 },
    east: { frames: 0 },
    west: { frames: 0 },
   },
  },
  {
   type: "#dve_liquid",
   id: "liquid-dream-ether",
   frames: 0,
   variations: {
    still: {
     frames: 6,
     animKeys: [1, 2, 3, 4, 5, 6, 5, 4, 3, 2],
     globalFrameTime: 2,
    },
   },
  },
  {
   type: "#dve_flora",
   id: "dreamgrass",
   frames: 0,
  },
]);
```

### File Structure 

The file structure for a texture is simple. The id of the texture is used to find its folder. The main texture must be named **default**. 
If it is animated then its name must be **default-1**. For each frame change the number at the end.
So what this would look like for an animated texture with no variations:

```console
liquid-dream-ether/default-1.png
liquid-dream-ether/default-2.png
liquid-dream-ether/default-3.png
```

For variations, you must name them the name of the variation. So if you had a variation named still that was animated it would be: 
```console
liquid-dream-ether/default.png
liquid-dream-ether/still-1.png
liquid-dream-ether/still-2.png
liquid-dream-ether/still-3.png
```

## Texture Data 
_The texture data also includes `TextureAnimationData`_
|Property| Type| Info|
|---|---|---|
| `type` | string | The type id of the texture. |
| `id` | string | The id for the texture. |
| `path` | undefined \| string | An override for the specific texture path. |
| `segment` | undefined \|string | The segment of the texture.EX `overlay` |
| `variations` | Record<string, `TextureAnimationData`>  | A record of texture variations and their animation data. |

## Texture Animation Data
|Property| Type| Info|
|---|---|---|
| `frames` | number | The number of animation frames for the texture. Must be set to 0 if it is not animated.  |
| `animKeys` | undefined \| number[] | If the texture is animated this must be set. It specifies the animation frame order. |
| `globalFrameTime` | undefined \| number | Sets a frame time for every frame of the animation. |
| `animKeyFrameTimes` | undefined \| number[]  | Sets a frame time for every given frame in the `animKeys` property. |





