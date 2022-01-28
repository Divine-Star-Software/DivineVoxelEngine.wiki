To use a voxel to populate the chunk data you must get its voxel pallet id and create an array.
The array must have at least three numbers. 

The first is the voxels id, the second is the voxel shape state, the third is the voxel sun light and color number.
```ts
//get palette id
const dreamstonepillarID = this.DVEW.worldGeneration.getVoxelIdFromGlobalPalette(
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