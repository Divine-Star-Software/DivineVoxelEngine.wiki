When your first initialize or re-initialize the engine you can pass it several options as an object. 

### Texture Options
_Textures must be the same width and height._
|Property| Info|
|---|---|
| width | The width of the textures. |
| height | The height of the textures. |
| animationTime | The time in milliseconds to run the texture animation interval. |

### World Options
|Property| Info|
|---|---|
| voxelPaletteMode  | The voxel palette mode for finding the true id of voxels. |

### Region Options
|Property| Info|
|---|---|
| regionXPow2 | The X size of a region defined as a power of 2. Ex. 4 would result in 16 meters. |
| regionZPow2 | The Z size of a region defined as a power of 2. |
| regionYPow2 | The Y size of a region defined as a power of 2. |

### Chunk Options
|Property| Info|
|---|---|
| chunkXPow2 | The X size of a chunk defined as a power of 2. Ex. 4 would result in 16 meters. |
| chunkZPow2 | The Z size of a chunk defined as a power of 2. |
| chunkYPow2 | The Y size of a chunk defined as a power of 2. |

### Updating Options 
|Property| Info|
|---|---|
| autoRebuild | Wether or not to rebuild on voxel add or remove. |
| rebuildMode  | Either "sync" or "async". Async mode will use the async build chunk functions. |

### Light Options
|Property| Info|
|---|---|
| doAO | Whether or not to calculate and display ambient occlusion. |
| doSunLight | Whether or not to calculate and display sunlight. |
| doRGBLight | Whether or not to calculate and display RGB light.  |
| autoRGBLight | Whether or not to auto calculate RGB light propagation and rebuild chunks. |
| autoSunLight | Whether or not to auto calculate Sun light propagation and rebuild chunks. |


### Voxel Options 
|Property| Info|
|---|---|
| doColors | Whether or not to calculate and display colored voxels. |

### Material Options 
|Property| Info|
|---|---|
| doAO | Whether or not to display ambient occlusion. |
| doSunLight | Whether or not display sunlight. |
| doRGBLight | Whether or not to display RGB light.  |
| disableFloraShaderEffects | Whether or not to disable the default flora shader effects. |
| disableFluidShaderEffects | Whether or not to disable the default fluid shader effects. |

### Meshing Options 
|Property| Info|
|---|---|
| maxBuilderThreads | The max amount of builder workers allowed to be created. |

Here is the settings type defintion:

```ts
export type EngineSettingsData = {
 textureOptions?: {
  width: number;
  height: number;
  animationTime: number;
 };
 world?: {
  voxelPaletteMode: "global" | "per-region" | "per-chunk";
 };
 regions?: {
  regionXPow2: number;
  regionYPow2: number;
  regionZPow2: number;
 };
 chunks?: {
  autoHeightMap: boolean;
  chunkXPow2: number;
  chunkYPow2: number;
  chunkZPow2: number;
 };
 updating?: {
  autoRebuild: boolean;
  rebuildMode: "sync" | "async";
 };
 lighting?: {
  doAO: boolean;
  doSunLight: boolean;
  doRGBLight: boolean;
  autoRGBLight: boolean;
  autoSunLight: boolean;
 };
 voxels?: {
  doColors: boolean;
 };
 materials?: {
  disableFloraShaderEffects: boolean;
  disableFluidShaderEffects: boolean;
  doAO: boolean;
  doSunLight: boolean;
  doRGBLight: boolean;
 };
 meshing?: {
  maxBuilderThreads: number;
 };
};
```