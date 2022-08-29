The **WorldData** object is very important because it holds all of the data for the chunks of the world. 

When generating data for the first time you can use the **paintVoxel** function. This will auto-create a region and chunk if it does not exist, add it to the right palette, and adjust the height map if need be. You should only use this function when generating a new chunk. If you need to update the chunk use the voxel add and remove functions.

To learn more about the paint voxel functions see: [Use Voxel](/Divine-Star-Software/DivineVoxelEngine/wiki/Use-Voxels)

## Other Functions

```ts
//Turns the given position into air
DVEW.worldData.setAir(x,y,z,0);
//Get the light value for the given position
DVEW.worldData.getLight(x,y,z);
//Set the current positions light value
DVEW.worldData.setLight(x,y,z,0);
//Get the voxel data for that position
DVEW.worldData.getVoxel(x,y,z);
//Get the first 32 bits of raw data for that position
DVEW.worldData.getData(x,y,z);
//Get the second 32 bits of raw data for that position
DVEW.worldData.getData(x,y,z, true);
//Set data functions are dangerous cause they do not update the chunks height map
//Set the first 32 bits of raw data for that position
DVEW.worldData.setData(x,y,z,0)
//Set the second 32 bits of raw data for that position
DVEW.worldData.setData(x,y,z,0,true)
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


