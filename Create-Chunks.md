
The engine auto-creates chunks when use the functions from the `worldData` which is part of the `DVEW` thread. They will be created when you use the `paintVoxel` function. 

If you want to get a blank chunk object you can do this:


```ts
const blankChunk = DVEW.worldGeneration.getBlankChunk();
```

Once you have your chunk is ready you have to add it to the world's current data by calling **setChunk** from the **worldData** object.
```ts
DVEW.worldData.setChunk(x, y, z, chunk);
```

