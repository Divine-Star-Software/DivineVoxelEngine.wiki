 To register a voxel you must first import and initialize them. Then you call **registerVoxel** from the voxel manager and pass it the object.

To add it to the global voxel palette you must call **registerVoxelForGlobalPalette**. 

To add the voxel to the per-chunk palette you must call **registerVoxelForPerChunkVoxelPalette**.

This will automatically add the voxel and all its states.

Here is an example:

```ts
import { Dreamestone } from "../Voxels/Solid/DreamStone.js";
import { DreamGrassBlock } from "../Voxels/Solid/DreamGrassBlock.js";
import { DebugBox } from "../Voxels/Solid/DebugBox.js";
import { DreamStonePillar } from "../Voxels/Solid/DreamStonePillar.js";
import { DreamGrass } from "../Voxels/Flora/DreamGrass.js";
import { LiquidDreamEther } from "../Voxels/Fluid/LiquidDreamEther.js";

export function RegisterVoxels(
 DVEW: DivineVoxelEngineWorld,
 voxelPaletteMode: "global" | "per-chunk"
) {
 //solid
 const debugBlock = new DebugBox(DVEW.voxelHelper);
 DVEW.voxelManager.registerVoxelData(debugBlock);
 const dreamStone = new Dreamestone(DVEW.voxelHelper);
 DVEW.voxelManager.registerVoxelData(dreamStone);
 const dreamStonePillar = new DreamStonePillar(DVEW.voxelHelper);
 DVEW.voxelManager.registerVoxelData(dreamStonePillar);
 const dreamGrassBlock = new DreamGrassBlock(DVEW.voxelHelper);
 DVEW.voxelManager.registerVoxelData(dreamGrassBlock);

 //flora
 const dreamGrass = new DreamGrass(DVEW.voxelHelper);
 DVEW.voxelManager.registerVoxelData(dreamGrass);

 //fluid
 const liquidDreamEther = new LiquidDreamEther(DVEW.voxelHelper);
 DVEW.voxelManager.registerVoxelData(liquidDreamEther);

 if (voxelPaletteMode == "global") {
  //solid
  DVEW.worldGeneration.registerVoxelForGlobalPalette(debugBlock);
  DVEW.worldGeneration.regiregisterVoxelForGlobalPalettesterAllStatesFromVoxelToGlobalPalette(dreamStone);
  DVEW.worldGeneration.registerVoxelForGlobalPalette(
   dreamStonePillar
  );
  DVEW.worldGeneration.registerVoxelForGlobalPalette(
   dreamGrassBlock
  );
  //flora
  DVEW.worldGeneration.registerVoxelForGlobalPalette(dreamGrass);
  //fluid
  DVEW.worldGeneration.registerVoxelForGlobalPalette(
   liquidDreamEther
  );
 }
 if (voxelPaletteMode == "per-chunk") {
  //solid
  DVEW.worldGeneration.registerVoxelForPerChunkVoxelPalette(debugBlock);
  DVEW.worldGeneration.registerVoxelForPerChunkVoxelPalette(dreamStone);
  DVEW.worldGeneration.registerVoxelForPerChunkVoxelPalette(
   dreamStonePillar
  );
  DVEW.worldGeneration.registerVoxelForPerChunkVoxelPalette(
   dreamGrassBlock
  );
  //flora
  DVEW.worldGeneration.registerVoxelForPerChunkVoxelPalette(dreamGrass);
  //fluid
  DVEW.worldGeneration.registerVoxelForPerChunkVoxelPalette(
   liquidDreamEther
  );
 }
}
```

