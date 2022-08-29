To add a voxel to the world's data for the first time you can use the **paintVoxel** function from World Data.

```ts
DVEW.worldData.paintVoxel("dve:dream-leafs", 0, 0, x, y, z);
DVEW.worldData.paintDualVoxel(
"dve:liquiddreamether",
0,
0,
"dve:dreamgrass",
0,
x,
y,
z
);
```

## The `paintVoxel` function
|Argument| Type| Info|
|---|---|---|
| `voxelId` | string | The id of the voxel to add. |
| `voxelStateId` | number | The voxel's state.|
| `shapeState` | number | The voxel's state shape state.|
| `x` | number | The world x position. |
| `y` | number | The world y position. |
| `z` | number | The world z position. |

## The `paintDualVoxel` function
Primarly used for creating under water voxels. 
|Argument| Type| Info|
|---|---|---|
| `voxelId` | string | The id of the voxel to add. |
| `voxelStateId` | number | The voxel's state.|
| `shapeState` | number | The voxel's state shape state.|
| `secondVoxelId` | string | The id of the second voxel to add. |
| `secondVoxelStateId` | string | The state of the second voxel. |
| `x` | number | The world x position. |
| `y` | number | The world y position. |
| `z` | number | The world z position. |


To add a new voxel after the world has been loaded you can use `requestVoxelAdd` and `requestVoxelBeRemoved`.

```ts
await DVEW.worldData.requestVoxelAdd("dve:dreamstonepillar","default",0,0, x, y, z);
await DVEW.worldData.requestVoxelBeRemoved(x,y,z);
```

## The `requestVoxelAdd` function
|Argument| Type| Info|
|---|---|---|
| `voxelId` | string | The id of the voxel to add. |
| `voxelStateId` | number | The voxel's state.|
| `shapeState` | number | The voxel's state shape state.|
| `x` | number | The world x position. |
| `y` | number | The world y position. |
| `z` | number | The world z position. |


## The `requestVoxelBeRemoved` function
|Argument| Type| Info|
|---|---|---|
| `x` | number | The world x position. |
| `y` | number | The world y position. |
| `z` | number | The world z position. |



