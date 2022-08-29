Voxels are defined as:
> Any of the discrete elements comprising a three-dimensional entity.

In the case of this engine, Voxels are used to create a 3d scene that uses polygon-based rendering. So, it does not do voxel base rendering but rather produces a standard 3d scene from voxel information. 


Voxels in this engine are stored in a flat array that is accessed like a 3d array. Each voxel is stored as an encoded number. They one way or another point to an object that given its data can produce its visual representation and possible side effects from the neighboring voxels. They can be any shape or size and can define their own data for things like light, ambient occlusion, and color calculation and grading. 

Each voxel in the engine is first created as an object then its id and states are mapped to a number either on a global or per-chunk level. 
The numbers are then used to populate the chunk data. The mapped voxel data is called a **Voxel Palette**. It is called that because the numbers from the palette are what is actually used to "paint" the world data with voxels. 

## Voxel Substances

The engine categorizes voxels into four substances. Them being:
| Substance | Info | 
| --- | --- |
| solid | Any solid object. |
| transparent | Any see-through solid object. |
| fluid | Any fluid-like object. |
| magma | Any magma-like object. |
| flora | Any plant-life-like object. |

Solid and transparent voxels are combined into the same mesh per chunk. 

Fluid, magma, and flora voxels have their own per-chunk mesh.

The voxel substances are also used to calculate exactly which face is exposed. So, for instance, flora voxels don't get culled when next to a solid one.

## Raw Voxel Data

Voxels are stored as encoded numbers in the chunk data. Encoded means the actual data for the voxel is not the number itself but the bits of the number.

In JavaScript, you can only work with 32 bits for a single number when doing bitwise operations. For the voxel data number, the first 16 bits of the number are used to store RGB and sunlight values. While the last 16 bits are used to store the voxels palette id. Here is an example of an air voxel with full sunlight and a blue light RGB light.:

```ts
//Note first index is on the farthest right.
const full_Sun_And_Blue_RGB_Light_Air = 0b0000_0000_0000_0000_1111_0000_0000_1111;
```

The engine has functions to deal with the encoding and decoding of the values so you don't have to do it yourself. 

Given the format of the data, we can store 65,536 voxels for any given voxel palette. While for the light values the engine stores sunlight and RGB light in 4 bits for each type which uses the rest of the available bits. This limits the values to a level of 0 - 15 for all light types.

The raw voxel data also has another 32 bit half for storing level, level state, shape state, and the other voxel id for dual voxels. 

First 32 bits. 
|Property| Bits | Info| Range|
|---|---|---|
| `sun light` | 4 | The sun light value for the voxel.| 0 - 15 |
| `red light` | 4 | The red light value for the voxel.| 0 - 15 |
| `green light` | 4 | The green light value for the voxel. |0 - 15 |
| `blue light` | 4 | The blue light value for the voxel|. 0 - 15 |
| `voxel id` | 16 | The true voxel id.| 0 - 65535 |


Second 32 bits. 
|Property| Bits | Info|Range|
|---|---|---|
| `level` | 4 | The level of the voxel (primarly used for water flow)| 0 - 15 |
| `level state` | 2 | The level of the voxel (primarly used for water flow).| 0 - 3 |
| `shape state` | 10 | The shape state for the voxel.| 0 - 1024 |
| `dual voxel id` | 16 | The true udal voxel id.| 0 - 65535  |

## Voxel Palettes

Voxel palettes are records that store voxel ids and their states. You can have one voxel in many states. Each state is registered to the voxel palette. 

They are used to make storing the voxel data more efficient. Luckily the engine handles all of this stuff for you so you don't have to worry too much about it. 

## Voxel Objects And Data

The voxel ids encoded into the chunk data point to different objects for different threads. In the `DVEC` thread they point to objects that implement the `VoxelConstructorObject` type. In the `DVEW` thread the id points to objects that are of the type `VoxelData`. 