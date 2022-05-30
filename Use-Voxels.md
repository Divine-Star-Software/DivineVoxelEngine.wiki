## Easy Add

To easily add a voxel to the world's data for the first time you can use the **paintVoxel** function from World Data.

```ts
DVEW.worldData.paintVoxel("dve:dreamstonepillar","default",x ,y ,z);
```
To add a new voxel after the world has been loaded you can use **requestVoxelAdd**

```ts
DVEW.worldData.requestVoxelAdd("dve:dreamstonepillar","default", x, y, z);
```



