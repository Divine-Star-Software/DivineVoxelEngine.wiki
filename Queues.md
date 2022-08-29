The voxel engine uses queues.

Most run queue functions have a filter function you can pass. The filter function is defined as:

```ts
type QueueFilter = (x: number, y: number, z: number) => 0 | 1 | 2
```

If it returns `0` it will get run in, if it returns `1` it will be added back to the queue and skipped, if it returns `2` it will just that and not add it back to the queue.

## Chunk Queues

| Property                   | Arguments                                                                         | Returns | Info                                                                        |
| -------------------------- | --------------------------------------------------------------------------------- | ------- | --------------------------------------------------------------------------- |
| `addToRebuildQue`          | `x` : number, `y` : number, `z`:number, substance : `VoxelSubstanceType` \| "all" | void    | Adds a chunk to the rebuild queue.                                          |
| `runRebuildQue`            | filter: `QueueFilter`                                                             | void    | Runs the rebuild queue.                                                     |
| `awaitAllChunksToBeBuilt`  |                                                                                   | Promise | Returns a promise that will resolve true when all chunks are done building. |
| `areAllChunksDoneBuilding` |                                                                                   | boolean | Returns true if all chunks in the queue are done building.                  |

### RGB Light

| Property                  | Arguments                              | Returns | Info |                                                                    
| ---- | --- | --- | --- |
| `addToRGBUpdateQue`       | `x` : number, `y` : number, `z`:number | void    | Adds a voxel to the RGB light update queue.     |                         
| `addToRGBRemoveQue`       | `x` : number, `y` : number, `z`:number | void    | Adds a voxel to the RGB light remove queue. |                              
| `runRGBUpdateQue`         || void    | Run the RGB light update queue.|                                         
| `runRGBRemoveQue`         || void    | Run the RGB light remove queue. |                                      
| `awaitAllRGBLightUpdates` || Promise | Returns a promise that will resolve when all RGB light updates are done. |
| `awaitAllRGBLightRemove`  || Promise | Returns a promise that will resolve when all RGB light removes are done. |
| `areRGBLightUpdatesAllDone`  || Promise | boolean | Returns true if all RGB light updates are done. |
| `areRGBLightRemovesAllDone`  || Promise | boolean | Returns true if all RGB light removes are done. |

### Sun Light

| Property                  | Arguments                              | Returns | Info |                                                                    
| ---- | --- | --- | --- |
| `addToSunLightUpdateQue`       | `x` : number, `y` : number, `z`:number | void    | Adds a voxel to the sunlight update queue.     |                         
| `addToSunLightRemoveQue`       | `x` : number, `y` : number, `z`:number | void    | Adds a voxel to the sunlight remove queue. |                              
| `runSunLightUpdateQue`         || void    | Run the sunlight update queue.|                                         
| `runSunLightRemoveQue`         || void    | Run the sunlight remove queue. |                                      
| `awaitAllSunLightUpdates` || Promise | Returns a promise that will resolve when all sunlight updates are done. |
| `awaitAllSunLightRemove`  || Promise | Returns a promise that will resolve when all sunlight removes are done. |
| `areSunLightUpdatesAllDone`  || Promise | boolean | Returns true if all sunlight updates are done. |
| `areSunLightRemovesAllDone`  || Promise | boolean | Returns true if all sunlight removes are done. |

### Sun Light Propagation

| Property                  | Arguments                              | Returns | Info |                                                                    
| ---- | --- | --- | --- |
| `addWorldColumnToSunLightQue`       | `x` : number, `z`:number | void    | Adds a world column to the sunlight propagation queue.     |                         
| `runWorldColumnSunLightAndUpateQue` || Promise | Returns a promise that will resolve when all sunlight propagation for world columns are done. |




