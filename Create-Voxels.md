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
| `id` | string | The id for the voxel. |
| `hooks` |  Record<`VoxelConstructorThreadHooks`,(`DVEB`: `DivineVoxelEngineBuilder`) => any> | A record of strings mapped to functions. The hooks run on certain events in the `DVEC` thread. |
| `process` | (`data`: `VoxelProcessData`, `DVEB`: `DivineVoxelEngineBuilder`) => void | A function that is called when processing a voxel for building a chunk mesh. |  
| `cullFace` | (`data`: `CullFaceOverride`) => boolean \| undefined | A function that is used to override face culling. |  
| `aoOverRide` | (`data`: `AOAddOverride`) => boolean \| undefined | A function that is used to override AO. |  


For more info about override functions see [ShapeOverrides](/Divine-Star-Software/DivineVoxelEngine/wiki/Shape-Overrides)

## Voxel Process Data
|Property | Type | Info |
|---|---|---|
| `exposedFaces` | number[] |An array of 0/1 numbers for the six faces that represent whether or not they are exposed. |
| `faceStates` | number[] |An array of 0/1 numbers for the six faces that represent whether or not the faces mesh quad should be flipped for smooth lighting | 
| `textureRotations` | number[] | An array of texture rotations for each cardinal direction. Rotations being `0`, `90`, `180`, `270`, or `360`.   | 
| `voxelState` | number | The number of the voxel state. |
| `level` | number | The number that defiens the voxel's current level.  |
| `levelState` | number | The number that defiens the voxel's level state.  |
| `voxelShapeState` | number | The number that defiens the voxel's current shape state.  |
| `aoTemplate` | number[] | The template being created for the ambient occlusion shading. |
| `lightTemplate` | number[] |The template being created for the lighting shading. |
| `uvTemplate` | number[] |The template being created for UV mapping of the mesh. |
| `shapeTemplate` |number[] | The template being created that represents the numbered version of the shapeId for each voxel. |
| `shapeStateTemplate` |number[] | The template being created that represents the shape states that will be passed to the voxel shape. |
| `x` | number |TThe current x position. |
| `y` | number |TThe current y position. |
| `z` | number |TThe current z position. |

In the process function, the UVS for each face that will be represented must be added to the UV template. 
To run the default sun ight, AO shading, color, and RGB lighting run:
```ts
  builder.processor.processVoxelLight(data);
  //to disable AO calc do this:
  builder.processor.processVoxelLight(data, true);
```


Here is an example voxel set up. 

#### VoxelData

```ts
import type { VoxelData } from "/dist/Meta/index";

export const DreamLampVoxelData: VoxelData = {
 name: "Dream Lamp",
 shapeId: "Box",
 id: "dve:dreamlamp",
 substance: "solid",
 lightSource: true,
 lightValue: 0b1111_0000_1111_0000,
 material : "stone",
 hardnress : 1000,
 physics: {
  collider: "Box",
  checkCollisions: true,
 },
};
```

#### VoxelBuilderThreadObject

```ts
import type { VoxelData } from "/dist/Meta/index";
let uv = 0;
export const DreamLampVoxelBuilderThread: VoxelConstructorObject = {
 id: "dve:dreamlamp",
 hooks: {
  texturesRegistered: (builder) => {
   uv = builder.textureManager.getTextureUV("solid", "dreamlamp");
  },
 },
 process: function (data, builder) {
  if (data.exposedFaces[0]) {
   data.uvTemplate.push(uv);
   data.overlayUVTemplate.push(0, 0, 0, 0);
  }
  if (data.exposedFaces[1]) {
   data.uvTemplate.push(uv);
   data.overlayUVTemplate.push(0, 0, 0, 0);
  }
  if (data.exposedFaces[2]) {
   data.uvTemplate.push(uv);
   data.overlayUVTemplate.push(0, 0, 0, 0);
  }
  if (data.exposedFaces[3]) {
   data.uvTemplate.push(uv);
   data.overlayUVTemplate.push(0, 0, 0, 0);
  }
  if (data.exposedFaces[4]) {
   data.uvTemplate.push(uv);
   data.overlayUVTemplate.push(0, 0, 0, 0);
  }
  if (data.exposedFaces[5]) {
   data.uvTemplate.push(uv);
   data.overlayUVTemplate.push(0, 0, 0, 0);
  }

  builder.processor.processVoxelLight(data);
 },
};

```