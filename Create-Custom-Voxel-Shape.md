To make a custom voxel shape you must first make a class that implements the **VoxelShapeInterface**.

It only has one function called **addToChunkMesh** that needs to be implemented. The function takes this data:

| Property | Info |
| --- | --- |
| positions | The positions array for the whole chunk mesh. | 
| indices | The indices array for the whole chunk mesh. | 
| RGBLightColors | The RGBLightColors array for the whole chunk mesh. | 
| sunLightColors | The sunLightColors array for the whole chunk mesh. | 
| AOColors | The AOColors array for the whole chunk mesh. | 
| colors | The colors array for the whole chunk mesh. | 
| uvs | The uvs array for the whole chunk mesh. | 
| face | An encoded number that describes what faces are visible | 
| indicieIndex | The index for the indicie count of the whole chunk mesh. | 
| unTemplate | An UInt16 Array that has each UV index created from the voxel. |
| uvTemplateIndex | The current index of the uvTemplate | 
| colorTemplate | An Float32 Array that has each color created from the voxel. |
| colorTemplateIndex | The current index of the colorTemplate. | 
| RGBLightTemplate | An Float32 Array that has each RGB light color created from the voxel. |
| rgbLightIndex | The current index of the RGBLightTemplate . | 
| sunLightTemplate | An Float32 Array that has each sunlight color created from the voxel. |
| sunlightIndex | The current index of the sunLightTemplate. | 
| aoTemplate|  An Float32 Array that has each sun light color created from the voxel. |
| aoIndex| The current index of the aoTemplate. | 
| position | An object that has the x, y, and x of the voxel. |

The function is called in a loop that builds each chunk mesh. You have direct access to update the data of the mesh based on the template data. 

The **ShapeHelper** class has some functions to do the default calculations for RGB light, sun-light, colors, and AO.

The function must return an object with the new indexes for the mesh indices and template indexes. 

The return data type is as follows:

| Property | Info |
| --- | --- |
| newIndicieIndex | The new index for the indices of the whole chunk mesh. | 
| newUVTemplateIndex | The new index for the uv template of the whole chunk mesh. | 
| newColorIndex | The new index for the color template of the whole chunk mesh. | 
| newRGBLightIndex | The new index for the RGB light color template of the whole chunk mesh. | 
| newSunLightIndex | The new index for the sun-light color template of the whole chunk mesh. | 
| newAOIndex | The new index for the s AO color template of the whole chunk mesh. | 

Here is an example shape:
```ts
import type { ShapeHelperInterface } from "Meta/Builder/Shapes/ShapeHelper.interface";
import type {
 VoxelShapeAddData,
 VoxelShapeAddReturnData,
 VoxelShapeInterface,
} from "Meta/Builder/Shapes/VoxelShape.interface";

type BoxFaceFunction = (data: VoxelShapeAddData) => VoxelShapeAddReturnData;

export class BoxVoxelShape implements VoxelShapeInterface {
 id = "Box";
 width: number = 0.5;
 depth: number = 0.5;
 height: number = 0.5;
 constructor(public shapeHelper: ShapeHelperInterface) {}
 faces: Record<number, BoxFaceFunction> = {
  //add top face
  0: (data: VoxelShapeAddData) => {
   data.positions.push(
    data.position.x + -this.width,
    data.position.y + this.height,
    data.position.z + -this.depth,
    data.position.x + -this.width,
    data.position.y + this.height,
    data.position.z + this.depth,
    data.position.x + this.width,
    data.position.y + this.height,
    data.position.z + this.depth,
    data.position.x + this.width,
    data.position.y + this.height,
    data.position.z + -this.depth
   );
   data.indices.push(
    data.indicieIndex + 3,
    data.indicieIndex + 2,
    data.indicieIndex,
    data.indicieIndex + 2,
    data.indicieIndex + 1,
    data.indicieIndex
   );
   const uv = data.unTemplate[data.uvTemplateIndex];
   data.uvs.push(0, 0, uv, 1, 0, uv, 1, 1, uv, 0, 1, uv);
   this.shapeHelper.calculateRGBLightColor(
    data.RGBLightColors,
    data.RGBLightTemplate,
    data.rgbLightIndex
   );
   this.shapeHelper.calculateAOColor(
    data.AOColors,
    data.aoTemplate,
    data.aoIndex
   );
   this.shapeHelper.calculateSunightColor(
    data.sunLightColors,
    data.sunLightTemplate,
    data.sunlightIndex
   );


   return {
    newIndicieIndex: data.indicieIndex + 4,
    newUVTemplateIndex: data.uvTemplateIndex + 1,
    newRGBLightIndex: data.rgbLightIndex + 4,
    newColorIndex: data.colorIndex + 4,
    newSunLightIndex: data.sunlightIndex + 4,
    newAOIndex: data.aoIndex + 4,
   };
  },
  //add bottom face
  1: (data: VoxelShapeAddData) => {
   data.positions.push(
    data.position.x + -this.width,
    data.position.y + -this.height,
    data.position.z + -this.depth,
    data.position.x + this.width,
    data.position.y + -this.height,
    data.position.z + -this.depth,
    data.position.x + this.width,
    data.position.y + -this.height,
    data.position.z + this.depth,
    data.position.x + -this.width,
    data.position.y + -this.height,
    data.position.z + this.depth
   );
   data.indices.push(
    data.indicieIndex + 2,
    data.indicieIndex + 1,
    data.indicieIndex,

    data.indicieIndex + 3,
    data.indicieIndex + 2,
    data.indicieIndex
   );
   const uv = data.unTemplate[data.uvTemplateIndex];
   data.uvs.push(0, 0, uv, 1, 0, uv, 1, 1, uv, 0, 1, uv);
   this.shapeHelper.calculateRGBLightColor(
    data.RGBLightColors,
    data.RGBLightTemplate,
    data.rgbLightIndex
   );
   this.shapeHelper.calculateAOColor(
    data.AOColors,
    data.aoTemplate,
    data.aoIndex
   );
   this.shapeHelper.calculateSunightColor(
    data.sunLightColors,
    data.sunLightTemplate,
    data.sunlightIndex
   );


   return {
    newIndicieIndex: data.indicieIndex + 4,
    newUVTemplateIndex: data.uvTemplateIndex + 1,
    newRGBLightIndex: data.rgbLightIndex + 4,
    newColorIndex: data.colorIndex + 4,
    newSunLightIndex: data.sunlightIndex + 4,
    newAOIndex: data.aoIndex + 4,
   };
  },
  //add west face
  2: (data: VoxelShapeAddData) => {
   data.positions.push(
    data.position.x + this.width,
    data.position.y + this.height,
    data.position.z + -this.depth,

    data.position.x + this.width,
    data.position.y + this.height,
    data.position.z + this.depth,

    data.position.x + this.width,
    data.position.y + -this.height,
    data.position.z + this.depth,

    data.position.x + this.width,
    data.position.y + -this.height,
    data.position.z + -this.depth
   );
   data.indices.push(
    data.indicieIndex + 2,
    data.indicieIndex + 1,
    data.indicieIndex,

    data.indicieIndex + 3,
    data.indicieIndex + 2,
    data.indicieIndex
   );
   const uv = data.unTemplate[data.uvTemplateIndex];
   data.uvs.push(0, 0, uv, 1, 0, uv, 1, 1, uv, 0, 1, uv);
   this.shapeHelper.calculateAOColor(
    data.AOColors,
    data.aoTemplate,
    data.aoIndex
   );
   this.shapeHelper.calculateRGBLightColor(
    data.RGBLightColors,
    data.RGBLightTemplate,
    data.rgbLightIndex
   );
   this.shapeHelper.calculateSunightColor(
    data.sunLightColors,
    data.sunLightTemplate,
    data.sunlightIndex
   );


   return {
    newIndicieIndex: data.indicieIndex + 4,
    newUVTemplateIndex: data.uvTemplateIndex + 1,
    newRGBLightIndex: data.rgbLightIndex + 4,
    newColorIndex: data.colorIndex + 4,
    newSunLightIndex: data.sunlightIndex + 4,
    newAOIndex: data.aoIndex + 4,
   };
  },
  //add east face
  3: (data: VoxelShapeAddData) => {
   data.positions.push(
    data.position.x + -this.width,
    data.position.y + this.height,
    data.position.z + this.depth,
    data.position.x + -this.width,
    data.position.y + this.height,
    data.position.z + -this.depth,

    data.position.x + -this.width,
    data.position.y + -this.height,
    data.position.z + -this.depth,
    data.position.x + -this.width,
    data.position.y + -this.height,
    data.position.z + this.depth
   );
   data.indices.push(
    data.indicieIndex + 2,
    data.indicieIndex + 1,
    data.indicieIndex,

    data.indicieIndex + 3,
    data.indicieIndex + 2,
    data.indicieIndex
   );
   const uv = data.unTemplate[data.uvTemplateIndex];
   data.uvs.push(0, 0, uv, 1, 0, uv, 1, 1, uv, 0, 1, uv);
   this.shapeHelper.calculateRGBLightColor(
    data.RGBLightColors,
    data.RGBLightTemplate,
    data.rgbLightIndex
   );
   this.shapeHelper.calculateAOColor(
    data.AOColors,
    data.aoTemplate,
    data.aoIndex
   );
   this.shapeHelper.calculateSunightColor(
    data.sunLightColors,
    data.sunLightTemplate,
    data.sunlightIndex
   );


   return {
    newIndicieIndex: data.indicieIndex + 4,
    newUVTemplateIndex: data.uvTemplateIndex + 1,
    newRGBLightIndex: data.rgbLightIndex + 4,
    newColorIndex: data.colorIndex + 4,
    newSunLightIndex: data.sunlightIndex + 4,
    newAOIndex: data.aoIndex + 4,
   };
  },
  //add north face
  4: (data: VoxelShapeAddData) => {
   data.positions.push(
    data.position.x + -this.width,
    data.position.y + this.height,
    data.position.z + -this.depth,

    data.position.x + this.width,
    data.position.y + this.height,
    data.position.z + -this.depth,
    data.position.x + this.width,
    data.position.y + -this.height,
    data.position.z + -this.depth,

    data.position.x + -this.width,
    data.position.y + -this.height,
    data.position.z + -this.depth
   );
   data.indices.push(
    data.indicieIndex + 2,
    data.indicieIndex + 1,
    data.indicieIndex,

    data.indicieIndex + 3,
    data.indicieIndex + 2,
    data.indicieIndex
   );
   const uv = data.unTemplate[data.uvTemplateIndex];
   data.uvs.push(0, 0, uv, 1, 0, uv, 1, 1, uv, 0, 1, uv);
   this.shapeHelper.calculateRGBLightColor(
    data.RGBLightColors,
    data.RGBLightTemplate,
    data.rgbLightIndex
   );
   this.shapeHelper.calculateAOColor(
    data.AOColors,
    data.aoTemplate,
    data.aoIndex
   );
   this.shapeHelper.calculateSunightColor(
    data.sunLightColors,
    data.sunLightTemplate,
    data.sunlightIndex
   );


   return {
    newIndicieIndex: data.indicieIndex + 4,
    newUVTemplateIndex: data.uvTemplateIndex + 1,
    newRGBLightIndex: data.rgbLightIndex + 4,
    newColorIndex: data.colorIndex + 4,
    newSunLightIndex: data.sunlightIndex + 4,
    newAOIndex: data.aoIndex + 4,
   };
  },
  //add south face
  5: (data: VoxelShapeAddData) => {
   data.positions.push(
    data.position.x + this.width,
    data.position.y + this.height,
    data.position.z + this.depth,
    data.position.x + -this.width,
    data.position.y + this.height,
    data.position.z + this.depth,
    data.position.x + -this.width,
    data.position.y + -this.height,
    data.position.z + this.depth,
    data.position.x + this.width,
    data.position.y + -this.height,
    data.position.z + this.depth
   );
   data.indices.push(
    data.indicieIndex + 2,
    data.indicieIndex + 1,
    data.indicieIndex,
    data.indicieIndex + 3,
    data.indicieIndex + 2,
    data.indicieIndex
   );
   const uv = data.unTemplate[data.uvTemplateIndex];
   data.uvs.push(0, 0, uv, 1, 0, uv, 1, 1, uv, 0, 1, uv);
   this.shapeHelper.calculateRGBLightColor(
    data.RGBLightColors,
    data.RGBLightTemplate,
    data.rgbLightIndex
   );
   this.shapeHelper.calculateAOColor(
    data.AOColors,
    data.aoTemplate,
    data.aoIndex
   );
   this.shapeHelper.calculateSunightColor(
    data.sunLightColors,
    data.sunLightTemplate,
    data.sunlightIndex
   );

   return {
    newIndicieIndex: data.indicieIndex + 4,
    newUVTemplateIndex: data.uvTemplateIndex + 1,
    newRGBLightIndex: data.rgbLightIndex + 4,
    newColorIndex: data.colorIndex + 4,
    newSunLightIndex: data.sunlightIndex + 4,
    newAOIndex: data.aoIndex + 4,
   };
  },
 };

 addToChunkMesh(data: VoxelShapeAddData) {
  data.position.x += this.width;
  data.position.z += this.depth;
  data.position.y += this.height;

  if (this.shapeHelper.util.isFaceExposexd(data.face, "top")) {
   const newData = this.faces[0](data);
   data.indicieIndex = newData.newIndicieIndex;
   data.uvTemplateIndex = newData.newUVTemplateIndex;
   data.rgbLightIndex = newData.newRGBLightIndex;
   data.aoIndex = newData.newAOIndex;
   data.colorIndex = newData.newColorIndex;
   data.sunlightIndex = newData.newSunLightIndex;
  }
  if (this.shapeHelper.util.isFaceExposexd(data.face, "bottom")) {
   const newData = this.faces[1](data);
   data.indicieIndex = newData.newIndicieIndex;
   data.uvTemplateIndex = newData.newUVTemplateIndex;
   data.rgbLightIndex = newData.newRGBLightIndex;
   data.aoIndex = newData.newAOIndex;
   data.colorIndex = newData.newColorIndex;
   data.sunlightIndex = newData.newSunLightIndex;
  }
  if (this.shapeHelper.util.isFaceExposexd(data.face, "west")) {
   const newData = this.faces[2](data);
   data.indicieIndex = newData.newIndicieIndex;
   data.uvTemplateIndex = newData.newUVTemplateIndex;
   data.rgbLightIndex = newData.newRGBLightIndex;
   data.aoIndex = newData.newAOIndex;
   data.colorIndex = newData.newColorIndex;
   data.sunlightIndex = newData.newSunLightIndex;
  }
  if (this.shapeHelper.util.isFaceExposexd(data.face, "east")) {
   const newData = this.faces[3](data);
   data.indicieIndex = newData.newIndicieIndex;
   data.uvTemplateIndex = newData.newUVTemplateIndex;
   data.rgbLightIndex = newData.newRGBLightIndex;
   data.aoIndex = newData.newAOIndex;
   data.colorIndex = newData.newColorIndex;
   data.sunlightIndex = newData.newSunLightIndex;
  }
  if (this.shapeHelper.util.isFaceExposexd(data.face, "north")) {
   const newData = this.faces[4](data);
   data.indicieIndex = newData.newIndicieIndex;
   data.uvTemplateIndex = newData.newUVTemplateIndex;
   data.rgbLightIndex = newData.newRGBLightIndex;
   data.aoIndex = newData.newAOIndex;
   data.colorIndex = newData.newColorIndex;
   data.sunlightIndex = newData.newSunLightIndex;
  }
  if (this.shapeHelper.util.isFaceExposexd(data.face, "south")) {
   const newData = this.faces[5](data);
   data.indicieIndex = newData.newIndicieIndex;
   data.uvTemplateIndex = newData.newUVTemplateIndex;
   data.rgbLightIndex = newData.newRGBLightIndex;
   data.aoIndex = newData.newAOIndex;
   data.colorIndex = newData.newColorIndex;
   data.sunlightIndex = newData.newSunLightIndex;
  }
  return {
   newIndicieIndex: data.indicieIndex,
   newUVTemplateIndex: data.uvTemplateIndex,
   newColorIndex: data.colorIndex,
   newRGBLightIndex: data.rgbLightIndex,
   newSunLightIndex: data.sunlightIndex,
   newAOIndex: data.aoIndex,
  };
 }
}
```