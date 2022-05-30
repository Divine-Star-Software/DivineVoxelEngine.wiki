Divine Voxel Engine runs in four separate contexts. Them being:
- Render Thread (`DVER`)
  - This is the main thread in the browser. Handles the rendering of the world. 
- World Thread (`DVEW`)
  - This thread handles all the world's data and syncs it between the threads using Shared Array Buffers. 
- Mesh Builder Thread (`DVEB`)
  - This thread handles the actual construction of the visual representation of the world data. 
  - Multiple Workers are needed for this. So, if you create the workers themselves you must create an array of them. 
- Propagation Thread (`DVEP`)
  - This thread handles things like light propagation and removal. 
  - Multiple Workers are needed for this. So, if you create the workers themselves you must create an array of them. 


For each part of the engine that runs in a thread, there is an object that you must import and run its `$INIT` function. 

Please note all `$INIT` functions are async so you must use `await` to ensure that everything works correctly. 

## Render Thread Initialization

For the render thread, you just import the `DVER` object into the main context of the browser. This thread will handle the initialization of all the other threads. Please note if you pass the a path is must be relative to the current location of the script. I recommend creating the Workers your self for production use. 

Its `$INIT` function will either take a path to the worker's script or the actual Worker objects.

But before you run the `$INIT` function make sure to register the textures beforehand. 

After your Babylon.js `scene` is set up you must pass the scene to the `DVER` `$SCENEINIT` function. 

### `DVER` `$INIT` fucntion paramets. 
|Property| Type | Note | 
|---|---|---|
| `worldWorker` | string \| Worker | The thread for `DVEW`. |
| `builderWorker` |  string \| Worker[] | The thread for `DVEB`. |
| `propagationWorker` | string \| Worker[] | The thread for `DVEP`. |
| `nexusWorker` | undefined \| string \| Worker | An optional thread. Its object is `DVEN`. |

You can also pass overrides for the engine settings here as well. Please see : [Engine Options](https://github.com/Divine-Star-Software/DivineVoxelEngine/wiki/Engine-Options)


This is the basic initialization for the main thread:

```ts
import { DVER } from "../../dist/Render/DivineVoxelEngineRender.js";
import { RegisterTexutres } from "../Shared/Functions/RegisterTextures.js";
RegisterTexutres(DVER);
//Before the babylon.js scene is created run:
await DVER.$INIT({
 worldWorker: "pathToWorldWorkerScript.js",
 builderWorker: "pathToWBuilderWorkerScript.js",
 propagationWorker: "pathPropagationWorkerScript.js",
});

//After the babylon.js scene is created run:
await DVER.$SCENEINIT({ scene: scene });
```

## World Thread Initialization

To initialize the world thread you must import the `DVEW` object into the world workers script. 

But before you run the `$INIT` function make sure to register the voxel data beforehand. 

You can pass a callback function or just use `await` to ensure that is ready to use. 

This is the basic initialization for the world thread:

```ts
import { DVEW } from "../../../dist/World/DivineVoxelEngineWorld.js";
import { RegisterVoxels } from "../../Shared/Functions/RegisterVoxelData.js";
//Make sure to register the voxels before running $INIT
RegisterVoxels(DVEW);
await DVEW.$INIT({ onReady: () => {} });
```

## Builder Thread Initialization

To initialize the builder thread you must import the `DVEB` object into the builder workers script. 

But before you run the `$INIT` function make sure to register the voxel builder thread objects and custom voxel shapes beforehand. 

You can pass a callback function or just use `await` to ensure that is ready to use. 

This is the basic initialization for the builder thread:

```ts
import { DVEB } from "../../../dist/Builder/DivineVoxelEngineBuilder.js";
import { RegisterVoxelsForBuilderThread } from "../../Shared/Functions/RegisterVoxelsBuilderThread.js";
//register your custom shapes if any
//then register voxel objects for the builder thread
 RegisterVoxelsForBuilderThread(DVEB);
await DVEB.$INIT({ onReady: () => {} });
```
## Propagation Thread Initialization

To initialize the propagation thread you must import the `DVEP` object into the world workers script. 

But before you run the `$INIT` function make sure to register the voxel data beforehand. 

You can pass a callback function or just use `await` to ensure that is ready to use. 

This is the basic initialization for the propagation thread:

```ts
import { DVEP } from "../../../dist/Propagation/DivineVoxelEngineWorldPropagation.js";
import { RegisterVoxels } from "../Functions/RegisterVoxelData.js";
//register voxel data
RegisterVoxels(DVEP);
await DVEP.$INIT({ onReady: () => {} });
```


