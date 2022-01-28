To create a voxel you must create a class that implements the VoxelInterface. 


All voxels must have VoxelData attached to them. 

The data is defined as:
|Property| Info|
|---|---|
| name | The full name of the voxel |
| id |  The id of the voxel. |
| shapeId | The string id of the default shape of the voxel. |  
| substance | The voxel substance type. |
| defaultState | The default state information for voxel palettes. |  
| states | An array of state information. This is not required. |  
| lightSource | An optional boolean that specifies if the voxel is a light source. |  
| lightValue | An optional number that specifies the voxel's encoded light value. |  

All voxels must have a process function that is passed VoxelProccessData. 

VoxelProcess data is defined as:
|Property| Info|
|---|---|
| voxelState | The string ID for the voxel's state. |
| voxelData | The data from the chunk for the voxel. It is an array of numbers. The second index is always the voxel's shape state. |
| exposedFaces | An array of 0/1 numbers for the six faces that represent whether or not they are exposed. |
| aoTemplate | The template being created for the ambient occlusion shading. |
| lightTemplate| The template being created for the lighting shading. |
| uvTemplate | The template being created for UV mapping of the mesh. |
| shapeTemplate | The template being created that represents the numbered version of the shapeId for each voxel. |
| shapeStateTemplate | The template being created that represents the shape states that will be passed to the voxel shape. |
| chunkX | The current chunk X position. |
| chunkY | The current chunk Y position. |
| chunkZ | The current chunk Z position. |
| x | The current x position relative to the chunk. |
| y | The current y position relative to the chunk. |
| z | The current z position relative to the chunk. |

In the process function, the UVS for each face that will be represented must be added to the UV template. 
To run the default sun light, AO shading, color, and RGB lighting run:
```ts
  this.voxelHelper.processVoxelLight(data, this);
```

Also in the process function, you must provide the current shape id for the voxel. To pass it the default id just do:
```ts
  data.shapeTemplate.push(this.trueShapeId);
```

If you want to override them you must push data onto the correct templates. 

Here is an example voxel:
```ts
import type {
 VoxelData,
 VoxelInteface,
 VoxelProcessData,
} from "../../../../out/Meta/World/Voxels/Voxel.types";
import type { VoxelHelperInterface } from "../../../../out/Meta/World/Voxels/VoxelHelper.interface";

export class Dreamestone implements VoxelInteface {
 data = <VoxelData>{
  name: "Dream Stone",
  shapeId: "Box",
  id: "dve:dreamstone",
  substance: "solid",
  defaultState: ["dve:dreamstone", 0],
 };
 hooks = {};
 trueShapeId = 0;

 constructor(public voxelHelper: VoxelHelperInterface) {}

 process(data: VoxelProcessData): void {
  let topUV = this.voxelHelper.textureManager.getTextureUV(
   "solid",
   "dreamstone",
   "grassy-top"
  );
  let bottomUV = this.voxelHelper.textureManager.getTextureUV(
   "solid",
   "dreamstone"
  );
  let sideUV = this.voxelHelper.textureManager.getTextureUV(
   "solid",
   "dreamstone",
   "grassy-side"
  );

  if (data.exposedFaces[0]) {
   data.uvTemplate.push(topUV);
  } else {
   sideUV = bottomUV;
  }
  if (data.exposedFaces[1]) {
   data.uvTemplate.push(bottomUV);
  }
  if (data.exposedFaces[2]) {
   data.uvTemplate.push(sideUV);
  }
  if (data.exposedFaces[3]) {
   data.uvTemplate.push(sideUV);
  }
  if (data.exposedFaces[4]) {
   data.uvTemplate.push(sideUV);
  }
  if (data.exposedFaces[5]) {
   data.uvTemplate.push(sideUV);
  }

//pass the shape state that was given
  data.shapeStateTemplate.push(data.voxelData[1]);
//pass the default shape id
  data.shapeTemplate.push(this.trueShapeId);
//do the default calculation for light colors
  this.voxelHelper.processVoxelLight(data, this);
  return;
 }
}
```