
To get a new chunk with an already populated 3d array of voxels just use the **getBlankChunk** function from the **WorldGeneration** helper class.

```ts
const chunk = DVEW.worldGeneration.getBlankChunk(false,myvoxels);
```

If you want just a blank chunk to work with you can do:

```ts
const blankChunk = DVEW.worldGeneration.getBlankChunk();
```

Once you have your chunk is ready you have to add it to the world's current data by calling **setChunk** from the **WorldData** class.
```ts
DVEW.worldData.setChunk(x, y, z, chunk);
```

