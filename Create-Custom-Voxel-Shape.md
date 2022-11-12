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
import { Builder } from "../../../Builder.js";
import type {
 VoxelShapeAddData,
 VoxelShapeInterface,
} from "Meta/Constructor/VoxelShape.types";
import type { DirectionNames } from "Meta/Util.types.js";
import type { FaceDataOverride } from "Meta/Constructor/OverRide.types.js";

const shapeDimensions = {
 width: 0.5,
 depth: 0.5,
 height: 0.5,
};

const tempDimensions = {
 width: 0.5,
 depth: 0.5,
 height: 0.5,
};

const processDefaultFaceData = (
 face: DirectionNames,
 data: VoxelShapeAddData
) => {
 const flip = Builder.shapeHelper.shouldFaceFlip(data.face, face);
 Builder.shapeBuilder.addFace(face, data.position, tempDimensions, data, flip);
 const rotation = Builder.shapeHelper.getTextureRotation(data.face, face);
 const uv = data.unTemplate[data.uvTemplateIndex];

 Builder.uvHelper.addUVs(face, {
  uvs: data.uvs,
  uv: uv,
  width: { start: 0, end: 1 * data.LOD },
  height: { start: 0, end: 1 * data.LOD },
  flipped: flip,
  rotoate: rotation,
 });
 Builder.uvHelper.processOverlayUVs(data);
 Builder.shapeHelper.calculateLightColor(
  data.RGBLightColors,
  data.sunLightColors,
  data.lightTemplate,
  data.lightIndex
 );
 Builder.shapeHelper.calculateAOColor(
  data.AOColors,
  data.aoTemplate,
  data.aoIndex
 );

 if (data.substance == "flora") {
  let animData = Builder.shapeHelper.meshFaceData.setAnimationType(3, 0);
  Builder.shapeHelper.addFaceData(animData, data.faceData);
 } else {
  Builder.shapeHelper.addFaceData(0, data.faceData);
 }

 data.uvTemplateIndex += 1;
 data.overylayUVTemplateIndex += 4;
 data.lightIndex += 4;
 data.colorIndex += 4;
 data.aoIndex += 4;
};

export const BoxVoxelShape: VoxelShapeInterface = {
 id: "Box",
 cullFaceOverrideFunctions: {},
 aoAddOverrideFunctions: {},
 aoFlipOverrideFunctions: {},
 registerShapeForCullFaceOverride(shapeId, func) {
  this.cullFaceOverrideFunctions[shapeId] = func;
 },
 registerShapeAOAddOverride(shapeId, func) {
  this.aoAddOverrideFunctions[shapeId] = func;
 },
 cullFaceOverride(data) {
  if (
   this.cullFaceOverrideFunctions[data.neighborVoxel.getVoxelShapeObj().id]
  ) {
   return this.cullFaceOverrideFunctions[
    data.neighborVoxel.getVoxelShapeObj().id
   ](data);
  }
  if (data.neighborVoxel.getVoxelShapeObj().id == "Stair") {
   return stairCull(data);
  }
  return data.default;
 },
 aoAddOverride(data) {
  if (this.aoAddOverrideFunctions[data.neighborVoxel.getVoxelShapeObj().id]) {
   return this.aoAddOverrideFunctions[data.neighborVoxel.getVoxelShapeObj().id](
    data
   );
  }
  const neighborShape = data.neighborVoxel.getVoxelShapeObj();
  if (neighborShape.id == "HalfBox") {
   if (data.neighborVoxel.getShapeState() == 0) {
    return false;
   }
  }
  if (neighborShape.id == "Box") {
   return true;
  }
  if (neighborShape.id == "Panel") {
   return false;
  }
  return data.default;
 },

 registerShapeAOFlipOverride(shapeId, func) {
  this.aoAddOverrideFunctions[shapeId] = func;
 },
 aoFlipOverride(data) {
  return false;
 },
 addToChunkMesh(data) {
  data.position.x += shapeDimensions.width * data.LOD;
  data.position.z += shapeDimensions.depth * data.LOD;
  data.position.y += shapeDimensions.height * data.LOD;
  tempDimensions.width = shapeDimensions.width * data.LOD;
  tempDimensions.height = shapeDimensions.height * data.LOD;
  tempDimensions.depth = shapeDimensions.depth * data.LOD;

  if (Builder.shapeHelper.isFaceExposexd(data.face, "top")) {
   processDefaultFaceData("top", data);
  }
  if (Builder.shapeHelper.isFaceExposexd(data.face, "bottom")) {
   processDefaultFaceData("bottom", data);
  }
  if (Builder.shapeHelper.isFaceExposexd(data.face, "east")) {
   processDefaultFaceData("east", data);
  }
  if (Builder.shapeHelper.isFaceExposexd(data.face, "west")) {
   processDefaultFaceData("west", data);
  }
  if (Builder.shapeHelper.isFaceExposexd(data.face, "south")) {
   processDefaultFaceData("south", data);
  }
  if (Builder.shapeHelper.isFaceExposexd(data.face, "north")) {
   processDefaultFaceData("north", data);
  }
  return Builder.shapeHelper.produceShapeReturnData(data);
 },
};

const stairCullFunctions: Record<
 DirectionNames,
 (data: FaceDataOverride) => boolean
> = {
 top: (data) => {
  const neighborVoxelShapeState = data.neighborVoxel.getShapeState();
  if (
   (neighborVoxelShapeState >= 0 && neighborVoxelShapeState <= 3) ||
   (neighborVoxelShapeState >= 8 && neighborVoxelShapeState <= 11)
  ) {
   return false;
  }
  return true;
 },
 bottom: (data) => {
  const neighborVoxelShapeState = data.neighborVoxel.getShapeState();
  if (
   (neighborVoxelShapeState >= 4 && neighborVoxelShapeState <= 7) ||
   (neighborVoxelShapeState >= 12 && neighborVoxelShapeState <= 15)
  ) {
   return false;
  }
  return true;
 },
 east: (data) => {
  const neighborVoxelShapeState = data.neighborVoxel.getShapeState();
  if (neighborVoxelShapeState == 1 || neighborVoxelShapeState == 5)
   return false;
  return true;
 },
 west: (data) => {
  const neighborVoxelShapeState = data.neighborVoxel.getShapeState();
  if (neighborVoxelShapeState == 3 || neighborVoxelShapeState == 7)
   return false;
  return true;
 },
 north: (data) => {
  const neighborVoxelShapeState = data.neighborVoxel.getShapeState();
  if (neighborVoxelShapeState == 0 || neighborVoxelShapeState == 4)
   return false;
  return true;
 },
 south: (data) => {
  const neighborVoxelShapeState = data.neighborVoxel.getShapeState();
  if (neighborVoxelShapeState == 2 || neighborVoxelShapeState == 6)
   return false;
  return true;
 },
};
const stairCull = (data: FaceDataOverride) => {
 return stairCullFunctions[data.face](data);
};
Footer
© 2022 GitHub, Inc.
Footer navigation
[Terms](https://docs.github.com/en/github/site-policy/github-terms-of-service)
[Privacy](https://docs.github.com/en/github/site-policy/github-privacy-statement)
```