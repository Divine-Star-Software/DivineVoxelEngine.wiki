## Easy Add

To easily add a voxel to the world's data for the first time you can use the **paintVoxel** function from World Data.

```ts
DVEW.worldData.paintVoxel("dve:dreamstonepillar","default",x ,y ,z);
```
To add a new voxel after the world has been loaded you can use **requestVoxelAdd**

```ts
DVEW.worldData.requestVoxelAdd("dve:dreamstonepillar","default", x, y, z);
```

## Manual Adding

To add a voxel manually you must first get its palette id and then call **paintVoxel** from World Generation. This will produce the correct id for the chunk.
Once you have the id you can just simply add it to the chunk data. 

To make that process easier you can use the Flat3DArray helper class. You can get an instance of it from the __UTIL__ class in any context.

```ts
  this._3dArray = this.DVEW.UTIL.getFlat3DArray();
```
Now here is a full example: 

```ts
//get palette id
const dreamstone = this.DVEW.worldGeneration.paintVoxel(
this.DVEW.worldGeneration.voxelPalette.getVoxelPaletteIdFromGlobalPalette(
    "dve:dreamstone",
    "default"
   )
  );
//create 3d array for chunk 
const chunkVoxels: any[][][] = [];
  for (let x = 0; x < +this.chunkWidth; x++) {
   for (let z = 0; z < this.chunkDepth; z++) {
    for (let y = 0; y < this.chunkHeight; y++) {
     if (y <= 61) {
       this._3dArray.setValue(x, y, z, chunkVoxels, dreamstone);
     }
    }
   }
  }
```

To use voxels from the per chunk palette you must do the following. 

When getting a blank chunk you must set the parameter to true to get a chunk with palette data.

To register and get voxel data to a chunk you can use the **Voxel Palette Helper**. It is a class attached to World Generation to help with voxel palettes. 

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


