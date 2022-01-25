To build a chunk you must call either **buildChunk** or **buildChunkAsync** from the DivineVoxelEngineWorld class. 

```ts
DVEW.buildChunkAsync(x, y, z);
DVEW.buildChunk(x, y, z);
```

This will create a chunk template and then send it to the ChunkMeshBuilder and or the FluidMeshBuilder to create the updated mesh. 

To remove a chunk you must call **removeChunk** from the same class:

```ts
DVEW.removeChunk(x,y,z);
```