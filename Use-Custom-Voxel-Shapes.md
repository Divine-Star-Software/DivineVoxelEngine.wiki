You can use your custom voxel shape by simply using its ID exactly like the built-in default shapes:

```ts
import type {
 VoxelData,
 VoxelInteface,
 VoxelProcessData,
} from "../../../../out/Meta/World/Voxels/Voxel.types";
import type { VoxelHelperInterface } from "../../../../out/Meta/World/Voxels/VoxelHelper.interface";

export class DreamGrass implements VoxelInteface {
 constructor(public voxelHelper: VoxelHelperInterface) {}
 data = <VoxelData>{
  name: "Dream Grass ",
  shapeId: "FullBoxDiagonalIntersection",
  id: "dve:dreamgrass",
  substance: "flora",
  defaultState: ["dve:dreamgrass", 0],
 };
 hooks = {};
 trueShapeId = 0;

 process(data: VoxelProcessData): void {
  const uv = this.voxelHelper.textureManager.getTextureUV(
   "flora",
   "dreamgrass"
  );

  data.shapeTemplate.push(this.trueShapeId);
  data.uvTemplate.push(uv, uv);
  data.aoTemplate.push(1, 1, 1, 1, 1, 1, 1, 1);
  this.voxelHelper.calculateVoxelLight(data, this);
 }
}
```

The true shape Id will be automatically set after the shapes are all registered. 

To get another shapedId you can use these two functions from the **VoxelHelper**.

```ts
//normal voxels
voxelHelper.getTrueShapeId("Box");
//fluid voxels
voxelHelper.getTrueFluidShapeId("SourceBlock");
```

