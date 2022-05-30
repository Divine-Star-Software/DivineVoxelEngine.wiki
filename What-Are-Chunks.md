Chunks are defined as a discrete area of the game world. They hold all the information for the voxels. 

All loaded chunks are stored in the **WorldData** class and are usually accessed and updated through it.

A chunk as an object has these properties: 

| Property | Type | Info | 
| --- | --- | --- |
| `proto` | number |Used to define the stage of the chunks generation. |
| `isEmpty` | boolean | Used to define an empty chunk. |
| `voxelsSAB` | SharedArrayBuffer | A SharedArrayBuffer for the voxel data. |
| `voxels` | Uint32Array | A Uint32Array for the voxel data. |
| `voxelsStatesSAB` | SharedArrayBuffer | A SharedArrayBuffer for the voxel states data. |
| `voxelsStates` | Uint32Array | A Uint32Array for the voxel states data. |
| `heightMapSAB` | SharedArrayBuffer | A SharedArrayBuffer for the heightmap data. |
| `heightMap` | Uint32Array | A Uint32Array for the heightmap data. |
| `minMaxMapSAB` | SharedArrayBuffer | A SharedArrayBuffer for the min max data. |
| `minMaxMap` | Uint32Array | A Uint32Array for the min max data. |
| `position` | number[] | Used to keep a reference of the position of the chunk. |


To see more about creating and updating a chunk please see [Create Chunks](/Divine-Star-Software/DivineVoxelEngine/wiki/Create-Chunks).