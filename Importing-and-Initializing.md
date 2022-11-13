Divine Voxel Engine uses various workers. Here is a list of the ones necessary for the engine to work in a specific context.
- Render Thread (`DVER`)
  - This is the main thread in the browser. Handles the rendering of the world and connects all threads. 
  - Can only be used in a browser.
- Server Thread (`DVES`)
  - This is the main thread in the Node.js server. Handles and connects all threads. 
  - Can only be used for a Node.Js server.
- World Thread (`DVEW`)
  - This thread handles all the world's data and syncs it between the threads using Shared Array Buffers. 
  - Needed in all contexts.
- Constructor Thread (`DVEC`)
  - This thread handles the actual construction of the visual representation of the voxel data. 
  - This thread also handles light updates, water flow, and multi-threaded world generation. 
  - Multiple Workers are needed for this. So, if you create the workers themselves you must create an array of them. 
  - Needed in all contexts.

For each part of the engine that runs in a thread, there is an object that you must import and run its `$INIT` function. 

Please note all `$INIT` functions are async so you must use `await` to ensure that everything works correctly. 

## Render Thread And Server Thread Initialization

For the render thread, you must import the `DVER` or `DVES` object into the main context of the browser or server. The object will handle the initialization of all the other threads. Please note if you pass a path it must be relative to the current location of the script. I recommend creating the Workers yourself for production use. 

Its `$INIT` function will either take a path to the worker's script or the actual Worker objects.

But before you run the `$INIT` function make sure to register the textures beforehand. 



### `DVER` & `DVES` `$INIT` fucntion paramets. 
|Property| Type | Note | 
|---|---|---|
| `worldWorker` | string \| Worker | The thread for `DVEW`. |
| `constructorWorker` |  string \| Worker[] | The thread for `DVEC`. |
| `nexusWorker` | undefined \| string \| Worker | An optional thread. Its object is `DVEN`. |
| `richWorldWorker` | undefined \| string \| Worker | An optional thread. Its object is `DVERW`. |
| `dataWorker` | undefined \| string \| Worker | An optional thread. Its object is `DVEDL`. |
| `fxWorker` | undefined \| string \| Worker | An optional thread. Its object is `DVEFX`. |

You can also pass overrides for the engine settings here as well. Please see : [Engine Options](https://github.com/Divine-Star-Software/DivineVoxelEngine/wiki/Engine-Options)

## Render Thread Initilzation 
This is the basic initialization for the render thread:


```ts
import { DVER } from "dist/Render/DivineVoxelEngineRender.js";
import { RegisterTexutres } from "Shared/Functions/RegisterTextures.js";
//register textures
RegisterTexutres(DVER);
//Before the babylon.js scene is created run:
const workers = SetUpWorkers(
 import.meta.url,
 "./World/world.js",
 "./Constructor/constructor.js",
);
await DVER.$INIT({
 worldWorker: workers.worldWorker,
 constructorWorker: workers. constructorWorkers,
});
//After the babylon.js scene is created run:
await DVER.$SCENEINIT({ scene: scene });
```
After your Babylon.js `scene` is set up you must pass the scene to the `DVER` `$SCENEINIT` function. 

## Server Thread Initilzation 
This is the basic initialization for the server thread:

```ts
import { DVES } from "dist/Server/DivineVoxelEngineServer.js";
const workers = SetUpWorkers(
 import.meta.url,
 "./World/world.js",
 "./Constructor/constructor.js",
);
DVES.$INIT({
 worldWorker: world,
 constructorWorker: constructors,
 server : {
    enabled : true
 }
});
```


## World Thread Initialization

To initialize the world thread you must import the `DVEW` object into the world workers script. 

But before you run the `$INIT` function make sure to register the voxel data beforehand. 

This is the basic initialization for the world thread:

```ts
import { DVEW } from "../../../dist/World/DivineVoxelEngineWorld.js";
import { RegisterVoxels } from "../../Shared/Functions/RegisterVoxelData.js";
//register the voxel data
RegisterVoxels(DVEW);
await DVEW.$INIT();
```

## Constructor Thread Initialization

To initialize the constructor thread you must import the `DVEC` object into the builder workers script. 

But before you run the `$INIT` function make sure to register the voxel constructor objects and voxel shapes beforehand. 

This is the basic initialization for the constructor thread:

```ts
import { DVEC } from "../../../dist/Constructor/DivineVoxelEngineConstructor.js";
import { RegisterVoxelsForConstructorThread } from "../../Shared/Functions/RegisterVoxelsConstructorThread.js";
//register your custom voxel shapes
//register voxel constructor objects 
RegisterVoxelsForConstructorThread(DVEC);
await DVEC.$INIT();
```
