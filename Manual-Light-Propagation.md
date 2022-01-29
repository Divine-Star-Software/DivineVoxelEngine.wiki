IF you disable auto sun and RGB light propagation you will have to do it yourself.

This will go over the steps on how to do manual light propagation. 

First, you need to get a new chunk full of air and add it to the world's data. Which you can do by:

```ts
const chunk = DVEW.worldGeneration.getBlankChunk(false);
DVEW.worldGeneration.chunkDataHelper.fillWithAir(chunk);
//generate the chunk with your word gen.
worldGen.generateChunk(chunk, x, 0, z);
DVEW.worldData.setChunk(x, 0, z, chunk);
```

To propagate RGB voxel light your first need to have either a voxel that is a light source or an air block with a non-zero light value. Then you can run **runRGBFloodFillAt** from the Illumatnion Manager.

```ts
const fullLight = 0b1111_1111_1111_1111;
DVEW.worldData.setLight(x, y, z, fullLight);
DVEW.worldGeneration.illumantionManager.runRGBFloodFillAt(x, y, z);
```

To remove the light you must run **runRGBFloodRemoveAt**. If the first parameter is set to true it will replace the voxel at the position with air.

```ts
DVEW.worldGeneration.illumantionManager.runRGBFloodRemoveAt(true, x, y, z);
```

To do sunlight propagation the process is similar but first, the chunk must have a heightmap and then fill the top air and light holding voxels with sunlight.
So, the process for creating the chunk is the same as above except there are two extra function calls. 
See below:
```ts
const chunk = DVEW.worldGeneration.getBlankChunk(false);
DVEW.worldGeneration.chunkDataHelper.fillWithAir(chunk);
worldGen.generateChunk(chunk, x, y, z);
//Create the chunk height map.
DVEW.worldGeneration.chunkDataHelper.createHeightMap(chunk, x, y, z);
//Fill with sun-light
DVEW.worldGeneration.illumantionManager.populateChunkAirWithInitlSunLight(chunk);
DVEW.worldData.setChunk(x, y, z, chunk);
```

Now to start the sun light propagation you must call **addChunkToSunLightUpdate** from the Illumnation Manager and then run **runSunLightUpdate**.
```ts
DVEW.worldGeneration.illumantionManager.addChunkToSunLightUpdate(chunk,x,y,z);
DVEW.worldGeneration.illumantionManager.runSunLightUpdate();
DVEW.buildChunk(x, y, z);
```

Now to remove sunlight you must run:
```ts
DVEW.worldGeneration.illumantionManager.runSunLightRemoveAt(x, y, z);
DVEW.buildChunk(x, y, z);
```


