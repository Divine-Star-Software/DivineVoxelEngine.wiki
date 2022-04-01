A pre-requisite for creating a custom Voxel Shape is an understanding of mesh data. Babylon.Js has some good documentation about creating a custom mesh from scratch which you can check out [here](https://doc.babylonjs.com/divingDeeper/mesh/creation/custom/custom). It will help you to understand what exactly is going when creating a Voxel Shape because all it is really doing is producing raw mesh data. 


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
| colorTemplate | A Float32 Array that has each color created from the voxel. |
| colorTemplateIndex | The current index of the colorTemplate. | 
| lightTemplate | A Float32 Array that has each encoded light color created from the voxel. |
| lightIndex | The current index of the light template. | 
| aoTemplate|  A Float32 Array that has each sun light color created from the voxel. |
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
| newLightIndex | The new index for the light color template of the whole chunk mesh. | 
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
   this.shapeHelper.calculateLightColor(
    data.RGBLightColors,
    data.sunLightColors,
    data.lightTemplate,
    data.lightIndex
   );
   this.shapeHelper.calculateAOColor(
    data.AOColors,
    data.aoTemplate,
    data.aoIndex
   );

   return {
    newIndicieIndex: data.indicieIndex + 4,
    newUVTemplateIndex: data.uvTemplateIndex + 1,
    newlightIndex: data.lightIndex + 4,
    newColorIndex: data.colorIndex + 4,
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
   this.shapeHelper.calculateLightColor(
    data.RGBLightColors,
    data.sunLightColors,
    data.lightTemplate,
    data.lightIndex
   );
   this.shapeHelper.calculateAOColor(
    data.AOColors,
    data.aoTemplate,
    data.aoIndex
   );

   return {
    newIndicieIndex: data.indicieIndex + 4,
    newUVTemplateIndex: data.uvTemplateIndex + 1,
    newlightIndex: data.lightIndex + 4,
    newColorIndex: data.colorIndex + 4,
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
   this.shapeHelper.calculateLightColor(
    data.RGBLightColors,
    data.sunLightColors,
    data.lightTemplate,
    data.lightIndex
   );
   this.shapeHelper.calculateAOColor(
    data.AOColors,
    data.aoTemplate,
    data.aoIndex
   );
   return {
    newIndicieIndex: data.indicieIndex + 4,
    newUVTemplateIndex: data.uvTemplateIndex + 1,
    newlightIndex: data.lightIndex + 4,
    newColorIndex: data.colorIndex + 4,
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
   this.shapeHelper.calculateLightColor(
    data.RGBLightColors,
    data.sunLightColors,
    data.lightTemplate,
    data.lightIndex
   );
   this.shapeHelper.calculateAOColor(
    data.AOColors,
    data.aoTemplate,
    data.aoIndex
   );
   return {
    newIndicieIndex: data.indicieIndex + 4,
    newUVTemplateIndex: data.uvTemplateIndex + 1,
    newlightIndex: data.lightIndex + 4,
    newColorIndex: data.colorIndex + 4,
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
   this.shapeHelper.calculateLightColor(
    data.RGBLightColors,
    data.sunLightColors,
    data.lightTemplate,
    data.lightIndex
   );
   this.shapeHelper.calculateAOColor(
    data.AOColors,
    data.aoTemplate,
    data.aoIndex
   );
   return {
    newIndicieIndex: data.indicieIndex + 4,
    newUVTemplateIndex: data.uvTemplateIndex + 1,
    newlightIndex: data.lightIndex + 4,
    newColorIndex: data.colorIndex + 4,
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
   this.shapeHelper.calculateLightColor(
    data.RGBLightColors,
    data.sunLightColors,
    data.lightTemplate,
    data.lightIndex
   );
   this.shapeHelper.calculateAOColor(
    data.AOColors,
    data.aoTemplate,
    data.aoIndex
   );
   return {
    newIndicieIndex: data.indicieIndex + 4,
    newUVTemplateIndex: data.uvTemplateIndex + 1,
    newlightIndex: data.lightIndex + 4,
    newColorIndex: data.colorIndex + 4,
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
   data.lightIndex = newData.newlightIndex;
   data.aoIndex = newData.newAOIndex;
   data.colorIndex = newData.newColorIndex;
  }
  if (this.shapeHelper.util.isFaceExposexd(data.face, "bottom")) {
   const newData = this.faces[1](data);
   data.indicieIndex = newData.newIndicieIndex;
   data.uvTemplateIndex = newData.newUVTemplateIndex;
   data.lightIndex = newData.newlightIndex;
   data.aoIndex = newData.newAOIndex;
   data.colorIndex = newData.newColorIndex;
  }
  if (this.shapeHelper.util.isFaceExposexd(data.face, "west")) {
   const newData = this.faces[2](data);
   data.indicieIndex = newData.newIndicieIndex;
   data.uvTemplateIndex = newData.newUVTemplateIndex;
   data.lightIndex = newData.newlightIndex;
   data.aoIndex = newData.newAOIndex;
   data.colorIndex = newData.newColorIndex;
  }
  if (this.shapeHelper.util.isFaceExposexd(data.face, "east")) {
   const newData = this.faces[3](data);
   data.indicieIndex = newData.newIndicieIndex;
   data.uvTemplateIndex = newData.newUVTemplateIndex;
   data.lightIndex = newData.newlightIndex;
   data.aoIndex = newData.newAOIndex;
   data.colorIndex = newData.newColorIndex;
  }
  if (this.shapeHelper.util.isFaceExposexd(data.face, "north")) {
   const newData = this.faces[4](data);
   data.indicieIndex = newData.newIndicieIndex;
   data.uvTemplateIndex = newData.newUVTemplateIndex;
   data.lightIndex = newData.newlightIndex;
   data.aoIndex = newData.newAOIndex;
   data.colorIndex = newData.newColorIndex;
  }
  if (this.shapeHelper.util.isFaceExposexd(data.face, "south")) {
   const newData = this.faces[5](data);
   data.indicieIndex = newData.newIndicieIndex;
   data.uvTemplateIndex = newData.newUVTemplateIndex;
   data.lightIndex = newData.newlightIndex;
   data.aoIndex = newData.newAOIndex;
   data.colorIndex = newData.newColorIndex;
  }
  return {
   newIndicieIndex: data.indicieIndex,
   newUVTemplateIndex: data.uvTemplateIndex,
   newColorIndex: data.colorIndex,
   newlightIndex: data.lightIndex,
   newAOIndex: data.aoIndex,
  };
 }
}

```