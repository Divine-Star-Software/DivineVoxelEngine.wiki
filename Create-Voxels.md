In order to create a voxel for the engine, you must create an object that is the type `VoxelData` and an object that is the type `VoxelBuilderThreadObject` for the `DVEB` thread.

## Voxel Data Type
|Property| Type |Info|
|---|---|---|
| `name` | string | The full name of the voxel |
| `id` | string |  The id of the voxel. |
| `shapeId` | string |  The string id of the default shape of the voxel. |  
| `substance` | `VoxelSubstanceType` | The voxel substance type. |
| `states` | number \| undefined | The total number of extra states for the voxel. |  
| `lightSource` | undefined \| boolean | An optional boolean that specifies if the voxel is a light source. |  
| `lightValue` | undefined \|  number | An optional number that specifies the voxel's encoded light value. |  
| `material` | string |  The material of the voxel. |  
| `hardness` | number |  The hardness of the voxel. |  
| `isRich` | boolean \| undefined | If set the voxel will be defined as rich data voxel. | 
| `physics` | `VoxelPhysicsData` | See table below for `VoxelPhysicsData` defintion. |

`VoxelPhysicsData`
|Property| Type |Info|
|---|---|---|
| `collider` | string | The name of the physics collider for the voxel. |
| `checkCollisions` | boolean | Whether or not collisions should be ignored for the voxel. |


## Voxel Builder Thread Object

|Property| Type |Info|
|---|---|---|
| `data` | `VoxelData` | The voxel's data. |
| `trueShapeId` | number |  A number for the voxel shape. Does not need to be manually set. Just include it in the object. |
| `hooks` |  Record<`VoxelBuilderThreadHooks`,(`DVEB`: `DivineVoxelEngineBuilder`) => any> | A record of strings mapped to functions. The hooks run on certain events in the `DVEB` thread. |
| `process` | (`data`: `VoxelProcessData`, `DVEB`: `DivineVoxelEngineBuilder`) => void | A function that is called when processing a voxel for building a chunk mesh. |  

## Voxel Process Data
|Property | Type | Info |
|---|---|---|
| `exposedFaces` | number[] |An array of 0/1 numbers for the six faces that represent whether or not they are exposed. |
| `faceStates` | number[] |An array of 0/1 numbers for the six faces that represent whether or not the faces mesh quad should be flipped for smooth lighting | 
| `voxelState` | string | The string ID for the voxel's state. |
| `voxelData` | number |The data from the chunk for the voxel. It is the encoded byte data. |
| `aoTemplate` | number[] | The template being created for the ambient occlusion shading. |
| `lightTemplate` | number[] |The template being created for the lighting shading. |
| `uvTemplate` | number[] |The template being created for UV mapping of the mesh. |
| `shapeTemplate` |number[] | The template being created that represents the numbered version of the shapeId for each voxel. |
| `shapeStateTemplate` |number[] | The template being created that represents the shape states that will be passed to the voxel shape. |
| `chunkX` | number |The current chunk X position. |
| `chunkY` | number |TThe current chunk Y position. |
| `chunkZ` | number |TThe current chunk Z position. |
| `x` | number |TThe current x position relative to the chunk. |
| `y` | number |TThe current y position relative to the chunk. |
| `z` | number |TThe current z position relative to the chunk. |

In the process function, the UVS for each face that will be represented must be added to the UV template. 
To run the default sun light, AO shading, color, and RGB lighting run:
```ts
  DVEB.voxelHelper.processVoxelLight(data, this);
```

Also in the process function, you must provide the current shape id for the voxel. To pass it the default id just do:
```ts
  data.shapeTemplate.push(this.trueShapeId);
```

If you want to override them you must push data onto the correct templates. 

Here is an example voxel set up. 

#### VoxelData

```ts
import type { VoxelData } from "dist/Meta/index";

export const DebugBoxVoxelData: VoxelData = {
 name: "Debug Box",
 shapeId: "Box",
 id: "dve:debugbox",
 substance: "solid",
 defaultState: ["dve:debugbox", 0],
 lightSource: true,
 lightValue: 0b1111_1111_1111_1111,
};

```

#### VoxelBuilderThreadObject

```ts
import type { VoxelBuilderThreadObject } from "dist/Meta/index";
import { DebugBoxVoxelData } from "./DebugBox.voxel.data.js";

export const DebugBoxVoxelBuilderThread: VoxelBuilderThreadObject = {
 data: DebugBoxVoxelData,
 trueShapeId: 1,
 hooks: {},
 process (data, DVEB) {
  let topUV = DVEB.textureManager.getTextureUV("solid", "debug", "top");
  let bottomUV = DVEB.textureManager.getTextureUV("solid", "debug", "bottom");
  let northUV = DVEB.textureManager.getTextureUV("solid", "debug", "north");
  let southUV = DVEB.textureManager.getTextureUV("solid", "debug", "south");
  let eastUV = DVEB.textureManager.getTextureUV("solid", "debug", "east");
  let westUV = DVEB.textureManager.getTextureUV("solid", "debug", "west");

  if (data.exposedFaces[0]) {
   data.uvTemplate.push(topUV);
  }
  if (data.exposedFaces[1]) {
   data.uvTemplate.push(bottomUV);
  }
  if (data.exposedFaces[2]) {
   data.uvTemplate.push(westUV);
  }
  if (data.exposedFaces[3]) {
   data.uvTemplate.push(eastUV);
  }
  if (data.exposedFaces[4]) {
   data.uvTemplate.push(northUV);
  }
  if (data.exposedFaces[5]) {
   data.uvTemplate.push(southUV);
  }
  data.shapeTemplate.push(this.trueShapeId);
  data.shapeStateTemplate.push(0);
  DVEB.voxelHelper.processVoxelLight(data, this.data);
 },
};

```