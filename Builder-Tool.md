The `BuilderTool` makes it easy to build chunks. 

Currently, it only works in the `WorldData` thread. 

```ts
const builder = new BuilderTool();
for (let x = startX; x < endX; x += 16) {
 for (let z = startZ; z < endZ; z += 16) {
  builder.setXZ(x, z).buildColumn();
 }
}
```

| Function | Arguments | Returns | Note |
|----------|-----------|---------|------|
| `setDimension` |   dimensionId : `string` | `self` | Sets the current dimension to build chunks from. |
| `setLOD` | LOD : `number` |`self`| WIP feature. Sets the level of detail (LOD) to build the chunk mesh at. | 
| `setXZ` | x: `number`,z:`number` |`self`| Sets the XZ position. | 
| `setXYZ` | x: `number`,y:`number`,z:`number` |`self`| Sets the XYZ position. | 
| `buildChunk` | |`self`| Builds the chunk at the current XYZ position. | 
| `fillColumn` | |`self`| Fills the column at the current XYZ position with chunks. | 
