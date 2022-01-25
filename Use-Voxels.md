To use a voxel to populate the chunk data you must get its voxel pallet id and create an array.
The array must have at least three numbers. The first is the voxels id, the second is the voxel shape state, the third is the voxel sun light and color number.
```ts
const dreamstonepillar = this.DVEW.worldGeneration.getVoxelIdFromGlobalPallet(
   "dve:dreamstonepillar:defualt"
  );
const dreamStoneVovxel = [dreamstonepillar, 0, 0b1111111111111111)];
const chunkVoxels: any[][][] = [];
const maxY = 61;
  for (let x = 0; x < +this.chunkWidth; x++) {
   for (let z = 0; z < this.chunkDepth; z++) {
    for (let y = 0; y < this.chunkHeight; y++) {
     if (y <= maxY) {
      chunkVoxels[x] ??= [];
      chunkVoxels[x][z] ??= [];
      chunkVoxels[x][z][y] = [...dreamStoneVovxel];
     }
    }
   }
  }
```