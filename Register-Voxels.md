When you register a voxel to a voxel palette you must pass it some data that define its state.
Most voxels will you just a default state. So in that case it is an array like this:
```ts
const defaultState = ["dve:dreamstone", 0]
```
The state array is the voxel id and then anything else you could need to get the true data for the voxel.

Please note that the state array is not stored in the voxel data. It is mapped to a number and the number is stored. 

So you could have multiple states attached to the same voxel. 

To register the default state for the global palette you must do this:

```ts
  DVEW.worldGeneration.addToGlobalVoxelPallet(
   `${dreamStone.data.id}:defualt`,
   dreamStone.data.defaultState
  );
```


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