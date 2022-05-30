The **WorldData** object is very important because it holds all of the data for the chunks of the world. 

When generating data for the first time you can use the **paintVoxel** function. This will auto-create a region and chunk if it does not exist, add it to the right palette, and adjust the height map if need be. You should only use this function when generating a new chunk. If you need to update the chunk use the voxel add and remove functions.

```ts
DVEW.worldData.paintVoxel("dve:dreamstonepillar","default",x ,y ,z);
```
Here are its parameters:

| Parameter | Type | Info |
| --- | --- | --- |
| `voxeId` | string | The string id of the voxel. |
| `voxelStateId` | string | The voxel's state id. |
| `x` | number | The world space position x to paint to. | 
| `y` | number | The world space position y to paint to. | 
| `z` | number | The world space position z to paint to. | 

### Add or Remove Voxels

To remove or add a voxel and auto rebuild chunks and run light updates you can do this:
```ts
//add
await DVEW.worldData.requestVoxelAdd(voxelId, voxelStateId, x, y, z);
//remove
await DVEW.worldData.requestVoxelBeRemoved(x, y, z);
```
#### Request Voxel Add

| Parameter | Type | Info |
| --- | --- | --- |
| `voxeId` | string | The string id of the voxel. |
| `voxelStateId` | string | The voxel's state id. |
| `x` | number | The world space position x to add to. | 
| `y` | number | The world space position y to add to. | 
| `z` | number | The world space position z to add to. | 

#### Request Voxel Remove

| Parameter | Type | Info |
| --- | --- | --- |
| `x` | number | The world space position x to remove. | 
| `y` | number | The world space position y to remove. | 
| `z` | number | The world space position z to remove. | 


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


