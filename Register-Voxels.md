 To register a voxel you must first import and initialize them. Then you call **registerVoxel** from the voxel manager and pass it the object.

To add it to the global voxel palette you must call **registerAllStatesFromVoxelToGlobalPalette**. This will automatically add the voxel and all its states.

Fiannly to register all your voxels you must do the following: 

```ts
import { Dreamestone } from "../Voxels/Solid/DreamStone.js";
import { DreamGrassBlock } from "../Voxels/Solid/DreamGrassBlock.js";
import { DebugBox } from "../Voxels/Solid/DebugBox.js";
import { DreamStonePillar } from "../Voxels/Solid/DreamStonePillar.js";
import { DreamGrass } from "../Voxels/Flora/DreamGrass.js";
import { LiquidDreamEther } from "../Voxels/Fluid/LiquidDreamEther.js";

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
  DVEW.worldGeneration.registerAllStatesFromVoxelToGlobalPalette(debugBlock);
  DVEW.worldGeneration.registerAllStatesFromVoxelToGlobalPalette(dreamStone);
  DVEW.worldGeneration.registerAllStatesFromVoxelToGlobalPalette(
   dreamStonePillar
  );
  DVEW.worldGeneration.registerAllStatesFromVoxelToGlobalPalette(dreamGrassBlock);
  //flora
  DVEW.worldGeneration.registerAllStatesFromVoxelToGlobalPalette(dreamGrass);
  //fluid
  DVEW.worldGeneration.registerAllStatesFromVoxelToGlobalPalette(liquidDreamEther);
 }
```
First, you import your custom voxels then initialize them. You must pass the VoxelHelper to each voxel.

After that, you run **registerVoxelData** from the VoxelManager.

If you are using a global voxel palette you then must add it to the global voxel palette. You do that easily by calling **registerAllStatesFromVoxelToGlobalPalette** which will add all the voxel states to the palette. 