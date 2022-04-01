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

Fluid, magma, and flora voxels have their own mesh. Flora and magma meshes have a per chunk mesh.

While the fluid voxel type is combined into one mesh for the whole world. 

The voxel substances are also used to calculate exactly which face is exposed. So, for instance, flora voxels don't get culled when next to a solid one.

## Voxel Data

Voxels are stored as encoded numbers in the chunk data. Encoded means the actual data for the voxel is not the number itself but the bits of the number.

In JavaScript, you can only work with 32 bits for a single number when doing bitwise operations. For the voxel data number, the first 16 bits of the number are used to store RGB and sunlight values. While the last 16 bits are used to store the voxels palette id. Here is an example of an air voxel with full sunlight and a blue light RGB light.:

```ts
//Note first index is on the farthest right.
const full_Sun_And_Blue_RGB_Light_Air = 0b0000_0000_0000_0000_1111_0000_0000_1111;
```

The engine has functions to deal with the encoding and decoding of the values so you don't have to do it yourself. 

Given the format of the data, we can store 65,536 voxels for any given voxel palette. While for the light values the engine stores sunlight and RGB light in 4 bits for each type which uses the rest of the available bits. This limits the values to a level of 0 - 15 for all light types.

## Voxel Palettes

Voxel palettes are records that store voxel ids and their states. You can have one voxel in many states. Each state is registered to the voxel palette. 

Voxel Palettes have two modes. They would be global and pre-region. Global means there is one static voxel palette for the current world data. Per-region means each region has its own voxel palette for each chunk to use. 

They are used to make storing the voxel data more efficient. Luckily the engine handles all of this stuff for you so you don't have to worry too much about it. 

## Voxel Interface

Each voxel palette id points to an object that implements the Voxel Interface. Though not an actual JavaScript object just a TypeScript type, it describes exactly what a voxel is and what it can do. The Voxel Interface specifies that each voxel object implements a process function which is called when a chunk is being processed. In that function, it can provide its textures, shape id, shape state, lighting, and colors. It can even check the voxels around it to change its textures as well as shape.
 
The Voxel Interface also specifies that each voxel must have a data property. This property is used to store the actual data about the voxel. It can store its substance type, light-emitting value, and states. 




