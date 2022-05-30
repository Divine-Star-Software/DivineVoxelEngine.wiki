A pre-requisite for creating a custom Voxel Shape is an understanding of mesh data. Babylon.Js has some good documentation about creating a custom mesh from scratch which you can check out [here](https://doc.babylonjs.com/divingDeeper/mesh/creation/custom/custom). It will help you to understand what exactly is going when creating a Voxel Shape because all it is really doing is producing raw mesh data. 


To make a custom voxel shape you must first make a class that implements the **VoxelShapeInterface**.

It only has one function called **addToChunkMesh** that needs to be implemented. The function takes this data:

| Property | Type | Info |
| --- | --- | --- |
| `positions` | number[] | The positions array for the whole chunk mesh. | 
| `indices` | number[] | The indices array for the whole chunk mesh. | 
| `RGBLightColors` | number[] | The RGBLightColors array for the whole chunk mesh. | 
| `sunLightColors` | number[] | The sunLightColors array for the whole chunk mesh. | 
| `AOColors` | number[] | The AOColors array for the whole chunk mesh. | 
| `colors` | number[] | The colors array for the whole chunk mesh. | 
| `uvs` | number[] | The uvs array for the whole chunk mesh. | 
| `face` | number | An encoded number that describes what faces are visible | 
| `indicieIndex`  | number | The index for the indicie count of the whole chunk mesh. | 
| `shapeStateTemplate` | number[] | A array for shape states. |
| `shapeStateIndex` | number | The current index of the shapeStateTemplate. | 
| `unTemplate` | number[]  | An array that has each UV index created from the voxel. |
| `uvTemplateIndex` | number | The current index of the uvTemplate | 
| `colorTemplate` | number[]  | An array that has each color created from the voxel. |
| `colorTemplateIndex` | number | The current index of the colorTemplate. | 
| `lightTemplate` | number  | number[] | An array that has each encoded light color created from the voxel. |
| `lightIndex` | number | The current index of the light template. | 
| `aoTemplate` | number[] |  An array that has each sun light color created from the voxel. |
| `aoIndex` | number | The current index of the aoTemplate. | 
| `position` | {`x`: number, `y`: number, `z`: number} | An object that has the x, y, and x of the voxel. |

The function is called in a loop that builds each chunk mesh. You have direct access to update the data of the mesh based on the template data. 

The **ShapeHelper** class has some functions to do the default calculations for RGB light, sun-light, colors, and AO.

The function must return an object with the new indexes for the mesh indices and template indexes. 

The return data type is as follows:

| Property |  Type | Info |
| --- | --- | --- |
| `newIndicieIndex` | number | The new index for the indices of the whole chunk mesh. | 
| `newUVTemplateIndex` | number | The new index for the uv template of the whole chunk mesh. | 
| `newColorIndex` | number | The new index for the color template of the whole chunk mesh. | 
| `newLightIndex` | number | The new index for the light color template of the whole chunk mesh. | 
| `newAOIndex` | number | The new index for the s AO color template of the whole chunk mesh. | 

Here is an example shape:
```ts
import { DVEB } from "../../../DivineVoxelEngineBuilder.js";
import type {
 VoxelShapeAddData,
 VoxelShapeInterface,
} from "Meta/Builder/Shapes/VoxelShape.interface";

type BoxFaceFunction = (data: VoxelShapeAddData) => void;

const shapeDimensions = {
 width: 0.5,
 depth: 0.5,
 height: 0.5,
};

const processDefaultFaceData = (data: VoxelShapeAddData, flip: boolean) => {
 const uv = data.unTemplate[data.uvTemplateIndex];
 if (!flip) {
  data.uvs.push(0, 0, uv, 1, 0, uv, 1, 1, uv, 0, 1, uv);
 } else {
  data.uvs.push(1, 0, uv, 1, 1, uv, 0, 1, uv, 0, 0, uv);
 }
 DVEB.shapeHelper.calculateLightColor(
  data.RGBLightColors,
  data.sunLightColors,
  data.lightTemplate,
  data.lightIndex
 );
 DVEB.shapeHelper.calculateAOColor(
  data.AOColors,
  data.aoTemplate,
  data.aoIndex
 );
 data.uvTemplateIndex += 1;
 data.lightIndex += 4;
 data.colorIndex += 4;
 data.aoIndex += 4;
};

const faceFunctions: Record<number, BoxFaceFunction> = {
 //add top face
 0: (data: VoxelShapeAddData) => {
  const flip = DVEB.shapeHelper.shouldFaceFlip(data.face, "top");
  DVEB.shapeBuilder.addFace("top", data.position, shapeDimensions, data, flip);
  processDefaultFaceData(data, flip);
 },
 //add bottom face
 1: (data: VoxelShapeAddData) => {
  const flip = DVEB.shapeHelper.shouldFaceFlip(data.face, "bottom");
  DVEB.shapeBuilder.addFace(
   "bottom",
   data.position,
   shapeDimensions,
   data,
   flip
  );
  processDefaultFaceData(data, flip);
 },
 //add east face
 2: (data: VoxelShapeAddData) => {
  const flip = DVEB.shapeHelper.shouldFaceFlip(data.face, "east");
  DVEB.shapeBuilder.addFace("east", data.position, shapeDimensions, data, flip);
  processDefaultFaceData(data, flip);
 },
 //add west face
 3: (data: VoxelShapeAddData) => {
  const flip = DVEB.shapeHelper.shouldFaceFlip(data.face, "west");
  DVEB.shapeBuilder.addFace("west", data.position, shapeDimensions, data, flip);
  processDefaultFaceData(data, flip);
 },
 //add north face
 4: (data: VoxelShapeAddData) => {
  const flip = DVEB.shapeHelper.shouldFaceFlip(data.face, "south");
  DVEB.shapeBuilder.addFace(
   "south",
   data.position,
   shapeDimensions,
   data,
   flip
  );
  processDefaultFaceData(data, flip);
 },
 //add south face
 5: (data: VoxelShapeAddData) => {
  const flip = DVEB.shapeHelper.shouldFaceFlip(data.face, "north");
  DVEB.shapeBuilder.addFace(
   "north",
   data.position,
   shapeDimensions,
   data,
   flip
  );
  processDefaultFaceData(data, flip);
 },
};

export const BoxVoxelShape: VoxelShapeInterface = {
 id: "Box",
 addToChunkMesh(data: VoxelShapeAddData) {
  data.position.x += shapeDimensions.width;
  data.position.z += shapeDimensions.depth;
  data.position.y += shapeDimensions.height;
  if (DVEB.shapeHelper.isFaceExposexd(data.face, "top")) {
   faceFunctions[0](data);
  }
  if (DVEB.shapeHelper.isFaceExposexd(data.face, "bottom")) {
   faceFunctions[1](data);
  }
  if (DVEB.shapeHelper.isFaceExposexd(data.face, "east")) {
   faceFunctions[2](data);
  }
  if (DVEB.shapeHelper.isFaceExposexd(data.face, "west")) {
   faceFunctions[3](data);
  }
  if (DVEB.shapeHelper.isFaceExposexd(data.face, "south")) {
   faceFunctions[4](data);
  }
  if (DVEB.shapeHelper.isFaceExposexd(data.face, "north")) {
   faceFunctions[5](data);
  }
  return DVEB.shapeHelper.produceShapeReturnData(data);
 },
};

```