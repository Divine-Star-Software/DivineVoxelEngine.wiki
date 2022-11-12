The `DataTool` allows you to directly work with world data. 

It works but loading in a specific XYZ positon from a set dimension. After the data is successfully loaded in you can get all the information for the voxel. 

```ts
const dataTool = new DataTool();
const x = 0;
const y = 60;
const z = 0;

if (!dataTool.loadIn(x, y, z)) {
 console.log(`No data at: ${x} ${y} ${z}`);
 return false;
}
let logData = `> raw : ${dataTool.data.raw}
> id: ${dataTool.getId()}
> string id: ${dataTool.getStringId()}
> state: ${dataTool.getState()}
> shape state: ${dataTool.getShapeState()}
> level: ${dataTool.getLevel()}
> level state: ${dataTool.getLevelState()}
> light value: ${dataTool.getLight()}`;
```

| Function | Arguments | Returns | Note | 
|----------|-----------|---------|------|
| `setDimension` | dimensionId :  `string` | `self`  | Sets the current dimension to load data in from. |      |
| `loadIn` | x : `number`, y : `number`,z : `number`| `boolean`  |  Loads in the given XYZ position. Returns false if it failed to load in. |
| `commit` | heightMapUpdate : `1` \| `2` \| `0` = 0 | `self` | Commits the raw voxel data to the current XYZ position. For `heightMapUpdate` use `1` for adding a voxel and use `2` for removing a voxel. Use `0` when you only change the properties of a voxel.  |
| `setSecondary` | `boolean` | `self `| If set to true the data tool will load and set data for the secondary voxel. |
| `loadInRaw` | rawData : `number[]` | `void` | Load in raw voxel data directly. |
| `getId` | base ?: `boolean` = false | `number`  | Returns the voxels numeric id. If `base` is set to true it will return the base id. |
| `getStringId` |   | `string`  | Returns the voxels string id. |
| `setId` | id : `number` | `self`  | Sets the id for the current voxel. |
| `isRenderable` | | `boolean`  | Returns true if the current voxel is able to be rendered into a mesh. |
| `getLight` | | `number`  | Returns the current light value. |
| `setLight` | | `number`  | Sets the current light value. |
| `getLevel` | | `number`  | Returns the current level value. |
| `setLevel` | | `number`  | Sets the current level value. |
| `getLevelState` | | `number`  | Returns the current level state value. |
| `setLevelState` | | `number`  | Sets the current level state value. |
| `getShapeState` | | `number`  | Returns the current shape state value. |
| `setShapeState` | | `number`  | Sets the current shape state value. |
| `getShapeId` | | `number`  | Returns the numeric shape id of the voxel. |
| `isLightSource` | | `boolean`  | Returns true if the current voxel is a light source. |
| `getLightSourceValue` | | `number`  | Returns light source value if the voxel is a light source. |
| `getSubstance` | | `VoxelSubstanceType`  | Returns voxels substance type. |
| `getTemplateSubstance` | | `VoxelTemplateSubstanceType`  | Returns voxels template substance type. |
| `getState` | | `number`  | Returns the current voxels state. |
| `isRich` | | `boolean`  | Returns true if the current voxel is a rich voxel. |
| `setAir` | | `self`  | Turns the current voxel into air. |
| `isAir` | | `boolean`  | Returns true if the voxel is air. |
| `setBarrier` | | `self`  | Turns the current voxel into a barrier. |
| `isBarrier` | | `boolean`  | Returns true if the voxel is a barrier. |
| `isSamevoxel` | x : `number`, y : `number`,z : `number`| `boolean`  |  Returns true if the current voxel and the one at the given XYZ position are the same. |

## Constructor Data Tool
The `ConstructorDataTool` has the same properties as the normal `DataTool`. 

It can only be used in the `Constructor`. 

Here are its extra functions: 
| Function | Arguments | Returns | Note | 
|----------|-----------|---------|------|
| `getVoxelShapeObj` | | `VoxelShapeInterface`| Returns the shape object for the current voxel. | 
| `getVoxelObj` | | `VoxelConstructorObject`| Returns the voxel constructor object for the current voxel. | 
