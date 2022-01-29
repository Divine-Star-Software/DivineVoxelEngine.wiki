To use a voxel to populate the chunk data you must get its voxel pallet id and create an array.
The array must have at least three numbers. 

The first is the voxels id, the second is the voxel shape state, the third is the voxel sun light and color number.
```ts
//get palette id
const dreamstonepillarID = this.DVEW.worldGeneration.getVoxelPaletteIdFromGlobalPalette(
   "dve:dreamstonepillar",
   "default"
  );
//create voxel data
const dreamStoneVovxel = [dreamstonepillarID, 0, 0b1111111111111111)];
//create 3d array for chunk 
const chunkVoxels: any[][][] = [];
  for (let x = 0; x < +this.chunkWidth; x++) {
   for (let z = 0; z < this.chunkDepth; z++) {
    for (let y = 0; y < this.chunkHeight; y++) {
     if (y <= 61) {
      chunkVoxels[x] ??= [];
      chunkVoxels[x][z] ??= [];
      //make sure to copy the voxel
      chunkVoxels[x][z][y] = [...dreamStoneVovxel];
     }
    }
   }
  }
```

To use voxels from the per chunk palette you must do the following. 

When getting a blank chunk you must set the parameter to true to get a chunk with palette data.

To register a and get voxel data to a chunk you can use the **Voxel Palette Helper**. It is a class attatched to World Generation to help with voxel palettes. 

Here is an example of how to use it:
```ts
 const chunk = DVEW.worldGeneration.getBlankChunk(true,true);
 DVEW.worldGeneration.voxelPaletteHelper.addToChunksVoxelPalette(
  chunk,
  dreamStonePillar.data.id,
  "default"
 );
 const paletteId = DVEW.worldGeneration.voxelPaletteHelper.getVoxelPaletteId(
  chunk,
  dreamStonePillar.data.id,
  "default"
 );
 if (paletteId) {
  const voxelData = DVEW.worldGeneration.voxelPaletteHelper.getVoxelData(
   chunk,
   paletteId
  );
  if (voxelData) {
   const voxelTrueId = voxelData[0];
   const voxelStateId = voxelData[1];
  }
 }
```


