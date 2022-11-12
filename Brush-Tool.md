The `BrushTool` is an object that allows you to easily add voxels into the world. 

You use voxels from the voxel palette to `paint` the world.

```ts
const brush = new BrushTool();
brush.setXYZ(0,0,0)
.setId("dve:liquiddreadether")
.paint();
```
## Properties
| Function | Parameters | Note | 
|----------|------------|------|
| `start` |  | Enables chunk caching. |
| `stop` |  | Disables chunk caching. |
| `setDimension` | id : `string` | Sets the current dimension to paint to. |
| `setXYZ` | x: `number`, y: `number`, z: `number` | Sets position to paint to. |
| `paint` |  | Paints the voxel with the current data. |
| `erease` |  | Ereases the voxel at the current position. |
| `setId`    | id: `string`, state : `number` = 0 | Sets the ID of the current voxel to paint. | 
| `setSecondaryId` | id: `string`, state : `number` = 0 | Sets the secondary ID of the current voxel to paint.|
| `setState` | state: `number` | Sets voxels state. |
| `setShapeState` | state: `number` | Sets voxels shape state. |
| `setRaw` | data : `number[]` | Loads in the raw voxel data into the tool. |
| `getRaw` | | Returns a number array that contains the raw voxel data for the brush's current voxel data. |

### Advanced Brush Tool
Currently only available in the `WorldData` thread the advanced `BrushTool` can be created like this:
```ts
import { DVEW } from "dve/World/DivineVoxelEngineWorld.js";
const brush = DVEW.getBrush();
```
## Properties
| Function | Parameters | Note | 
|----------|------------|------|
|  `paintAndUpdate` | onDone ?: `Function` | Paint voxel and update the world and then rebuild chunks. |
|  `ereaseAndUpdate` | onDone ?: `Function` | Erease voxel and update the world and then rebuild chunks. |
|  `paintAndAwaitUpdate` |  | Returns a promise to wait for `paintAndUpdate` to finish. |
|  `ereaseAndAwaitUpdate` | | Returns a promise to wait for `ereaseAndUpdate` to finish. |
|  `explode` | radius : `number` = 6, onDone ?: `Function` | Explodes an area at the current position with the provided radius. |



