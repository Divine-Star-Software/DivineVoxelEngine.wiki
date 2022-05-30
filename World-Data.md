The **WorldData** object is very important because it holds all of the data for the chunks of the world. 

When generating data for the first time you can use the **paintVoxel** function. This will auto-create a region and chunk if it does not exist, add it to the right palette, and adjust the height map if need be. You should only use this function when generating a new chunk. If you need to update the chunk use the voxel add and remove functions.

```ts
DVEW.worldData.paintVoxel("dve:dreamstonepillar","default",x ,y ,z);
```
Here are its parameters:

| Parameter | Info |
| --- | --- |
| voxeId | The string id of the voxel. |
| voxelStateId | The voxel's state id. |
| x | The world space position x to paint to. | 
| y | The world space position y to paint to. | 
| z | The world space position z to paint to. | 

### Add or Remove Voxels

To remove or add a voxel and auto rebuild you can do this:
```ts
//add
await DVEW.worldData.requestVoxelAdd(x, y, z, voxelId, voxelStateId);
//remove
await DVEW.worldData.requestVoxelBeRemoved(x, y, z);
```
#### Request Voxel Add

| Parameter | Info |
| --- | --- |
| voxeId | The string id of the voxel. |
| voxelStateId | The voxel's state id. |
| x | The world space position x to add the voxel to. | 
| y | The world space position y to add the voxel to. | 
| z | The world space position z to add the voxel to. | 

#### Request Voxel Remove

| Parameter | Info |
| --- | --- |
| x | The world space position x to remove. | 
| y | The world space position y to remove. | 
| z | The world space position z to remove. | 


## Other Functions

```ts
DVEW.worldData.setAir(x,y,z,0);
DVEW.worldData.getLight(x,y,z);
DVEW.worldData.setLight(x,y,z,0);
DVEW.worldData.getVoxel(x,y,z);
DVEW.worldData.getData(x,y,z);
//Dangerous to use unless you know what you are doing. 
DVEW.worldData.setData(x,y,z,0)
```

With them, you can add and access voxel data anywhere without worrying about the relative position. 

But given a chunk X, Y, and Z the actual positon of a voxel is defined as:

```ts
const trueX = voxelRelativePosition.x + ChunkX;
const trueY = voxelRelativePosition.y + ChunkY;
const trueZ = voxelRelativePosition.z + ChunkZ;
```

### Chunks

To get and set chunks you can do:

```ts
//set
DVEW.worldData.setChunk(x, y, z, chunkData);
//get
const otherChunk = DVEW.worldData.getChunk(x, y, z);
//remove
DVEW.worldData.removeChunk(x, y, z);
```


