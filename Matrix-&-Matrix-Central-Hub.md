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
//sync global palette in all threads 
DVEW.matrixCentralHub.syncGlobalVoxelPalette();
//sync global palatte in a specific thread
DVEW.matrixCentralHub.syncGlobalVoxelPaletteInThread("my-thread");
//sync region palatte in all threads 
DVEW.matrixCentralHub.syncRegionVoxelPalette(0,0,0);
//sync region palatte in a specific thread
DVEW.matrixCentralHub.syncRegionVoxelPaletteInThread("my-thread",0,0,0);
```

In order to access the chunk data from the other thread please see: [Matrix Hub & World Matrix](/Divine-Star-Software/DivineVoxelEngine/wiki/Matrix-Hub-&-World-Matrix).




