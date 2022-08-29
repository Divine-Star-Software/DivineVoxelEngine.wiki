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

| Property            | Arguments                              | Returns | Info                                        |
| ------------------- | -------------------------------------- | ------- | ------------------------------------------- |
| `addToRGBUpdateQue` | `x` : number, `y` : number, `z`:number | void    | Adds a voxel to the RGB light update queue. |
| `addToRGBRemoveQue` | `x` : number, `y` : number, `z`:number | void    | Adds a voxel to the RGB light remove queue. |
| `runRGBUpdateQue`   |                                        | void    | Run the RGB light update queue.             |
| `runRGBRemoveQue`   |                                        | void    | Run the RGB light update queue.             |
