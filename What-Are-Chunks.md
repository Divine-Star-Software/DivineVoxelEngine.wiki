Chunks are defined as a discrete area of the game world. They hold all the information for the voxels. 

All loaded chunks are stored in the **WorldData** class and are usually accessed and updated through it.

A chunk as an object has these properties: 

| Property | Info | 
| --- | --- |
| voxelPallete | If not using the global voxel palette it must have a voxel palette. |
| voxels | A 3d array of number arrays that define the voxel data for the chunk. |
| maxMinHiehgt | An array of numbers used for quick calculation. |
| heightMap | A 2d array of numbers that define the chunks height map. |
| isEmpty | Used to define an empty chunk. |

To see more about creating and updating a chunk please see [Create Chunks](/Divine-Star-Software/DivineVoxelEngine/wiki/Create-Chunks).