The `TaskTool` allows you to add to and trigger task queues for the `Constructor` thread. 

It can be used to fill columns with sunlight for global illumination and trigger liquid flow. 



```ts
const tasks = new TaskTool();
for (let x = startX; x < endX; x += 16) {
 for (let z = startZ; z < endZ; z += 16) {
  WorldGen.generateWorldColumn(x, z);
  tasks.light.worldSun.add(x, z);
 }
}
await tasks.light.worldSun.runAndAwait();
```

The tool is comprised of objects that represent a group of tasks. Each tasks itself has these functions:
| Function | Arguments | Note | 
|----------|-----------|------|
| `add`      | unique per tasks | Adds to the task queue. |
| `run`    | onDone ?: `Function`| Runs the tasks queue and triggers a callback when all tasks are done. |
| `runAndAwait`    | | Runs the tasks queue and returns a promise that resolves when all tasks are done. |

## All Tasks 
### Light
```ts
tasks.light.rgb.update.add(x,y,z);
tasks.light.rgb.remove.add(x,y,z);
tasks.light.sun.update.add(x,y,z);
tasks.light.sun.remove.add(x,y,z);
tasks.light.worldSun.add(x,z);
```
| Tasks | Add Arguments | Note | 
|----------|-----------|------|
| `rgb`.`update` | x : `number`, y : `number`, z : `number` | Adds the xyz position to the RGB light update tasks queue. | 
| `rgb`.`remove` | x : `number`, y : `number`, z : `number`  | Adds the xyz position to the RGB light remove tasks queue. |
| `sun`.`update` | x : `number`, y : `number`, z : `number` | Adds the xyz position to the sunlight update tasks queue. | 
| `sun`.`remove` | x : `number`, y : `number`, z : `number`  | Adds the xyz position to the sunlight remove tasks queue. | 
| `worldSun` | x : `number`, z : `number`, y : `number` = 0  | Adds the column at the given xyz position to the world sun tasks queue. | 
### Flow
```ts
tasks.flow.update.add(x,y,z);
tasks.flow.remove.add(x,y,z);
```
| Tasks | Add Arguments | Note | 
|----------|-----------|------|
| `update` | x : `number`, y : `number`, z : `number` | Adds the xyz position to the flow update tasks queue. | 
| `remove` | x : `number`, y : `number`, z : `number` | Adds the xyz position to the flow remove tasks queue. | 
### Build
```ts
tasks.build.chunk.add(x,y,z);
```
| Tasks | Add Arguments | Note | 
|----------|-----------|------|
| `chunk` | x : `number`, y : `number`, z : `number` | Adds the chunk at the given xyz position to the chunk build tasks queue. | 
### Explosion
```ts
tasks.explosion.add(x,y,z);
```
| Tasks | Add Arguments | Note | 
|----------|-----------|------|
| `explosion` | x : `number`, y : `number`, z : `number`, radius : `number` | Adds the given xyz position and radius to the explosion tasks queue. | 
### Voxel Update
```ts
tasks.voxelUpdate.erease.add(x,y,z);
tasks.voxelUpdate.paint.add(x,y,z,brush.getRaw());
```
| Tasks | Add Arguments | Note | 
|----------|-----------|------|
| `erease` | x : `number`, y : `number`, z : `number`, radius : `number` | Adds the given xyz position to the erase tasks queue. | 
| `paint` | x : `number`, y : `number`, z : `number`, radius : `number` | Adds the given xyz position and raw voxel data to the paint tasks queue. | 

