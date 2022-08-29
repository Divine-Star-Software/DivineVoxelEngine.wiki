The engine has a way to share chunk data between multiple worker threads. In order to do that you must use the `matrix` and `matrixCentralHub` objects of `DVEW`. 

The `matrix` object is responsible for storing the shared chunk array buffers. While the `matrixCentralHub` is responsible for syncing and releasing the chunk data between the threads. 

```ts
//register thread
DVEW.matrixCentralHub.registerThread("my-thread",new Worker("./path-to-worker.js"));
//sync chunk in all threads
DVEW.matrixCentralHub.syncChunk(0,0,0);
//release chunk in all threads
DVEW.matrixCentralHub.releaseChunk(0,0,0);
//sync chunk in thread
DVEW.matrixCentralHub.syncChunkInThread("my-thread",0,0,0);
//release chunk in a thread
DVEW.matrixCentralHub.releaseChunkInThread("my-thread",0,0,0);
```

To correctly access the voxel data you must sync the voxel palette which you can do with these functions:
```ts
//sync voxel palette in all threads 
DVEW.matrixCentralHub.syncVoxelPalette();
//sync voxel palette in a specific thread
DVEW.matrixCentralHub.syncVoxelPaletteInThread("my-thread");
```

To sync voxel data in a thread(s) you can do:
```ts
//sync voxel data in all threads 
DVEW.matrixCentralHub.syncVoxelData();
//sync voxel data in a threads 
DVEW.matrixCentralHub.syncVoxelDataInThread("my-thread");
```

In order to access the chunk data from the other thread please see: [Matrix Hub & World Matrix](/Divine-Star-Software/DivineVoxelEngine/wiki/Matrix-Hub-&-World-Matrix).




