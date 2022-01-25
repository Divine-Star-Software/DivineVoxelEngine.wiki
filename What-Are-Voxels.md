Voxels are defined as:
> Any of the discrete elements comprising a three-dimensional entity.

In the case of this engine, Voxels are used to create a 3d scene that uses polygon-based rendering. So, it does not do voxel base rendering but rather produces a standard 3d scene from voxel information. 


Voxels in this engine are stored in a 3D array as an array of numbers. They one way or another point to an object that given its data can produce its visual representation and possible side effects from the neighboring voxels. They can be any shape or size and can define their own data for things like light, ambient occlusion, and color calculation and grading. 

Each voxel in the engine is first created as an object then its id and states are mapped to a number either on a global or per-chunk level. 
The numbers are then used to populate the chunk data. The mapped voxel data is called a **Voxel Palette**. It is called that because the numbers from the palette are what is actually used to "paint" the world data with voxels. 

## Voxel Substances

The engine categorizes voxels into four substances. Them being:
| Substance | Info | 
| --- | --- |
| solid | A solid object. |
| transparent | A see-through solid object. |
| fluid | Any fluid-like object. |
| magma | Any magma-like object. |
| flora | Any plant-life-like object. |

Solid and transparent voxels are combined into the same mesh per chunk. 

Fluid, magma, and flora voxels have their own mesh. Flora and magma meshes have a per chunk mesh.

While the fluid voxel type is combined into one mesh for the whole world. 

The voxel substances are also used to calculate exactly which face is exposed. So, for instance, flora voxels don't get culled when next to a solid one.


