## Build & Rebuild Single Chunks

To build a chunk you must call either **buildChunk** or **buildChunkAsync** from the DivineVoxelEngineWorld class. 

```ts
DVEW.buildChunkAsync(x, y, z);
DVEW.buildChunk(x, y, z);
```
This will create a chunk template and then send it to the ChunkMeshBuilder and or the FluidMeshBuilder to create the updated mesh. 

You can only create the fluid mesh after you call **buildChunk** for the whole world or the updated chunk.

To build and re-build the world's fluid mesh you must call:

```ts
 DVEW.buildFluidMesh();
```


To remove a chunk you must call **removeChunk** from the same class:

```ts
DVEW.removeChunk(x,y,z);
```

## Run The Rebuild Chunk Queue 
The engine keeps track of which chunks need to be re-built after lighting updates and voxel add/remove. 
To run the re-build queue  or to empty it you can use:

```ts
//run
DVEW.runChunkRebuildQue();
DVEW.runChunkRebuildQueAsync();
//clear
DVEW.clearChunkRebuildQue()
```
