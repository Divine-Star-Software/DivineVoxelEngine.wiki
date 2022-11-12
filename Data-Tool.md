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
| `loadIn` | x : number, y : `number`,z : `number`| `boolean`  |  Loads in the given XYZ position. Returns false if it failed to load in. |
| `getLight` | | `number`  | Returns the current light value. |
| `setLight` | | `number`  | Sets the current light value. |
| `getLevel` | | `number`  | Returns the current level value. |
| `setLevel` | | `number`  | Sets the current level value. |
| `getLevelState` | | `number`  | Returns the current level state value. |
| `setLevelState` | | `number`  | Sets the current level state value. |
| `getShapeState` | | `number`  | Returns the current shape state value. |
| `setShapeState` | | `number`  | Sets the current shape state value. |

