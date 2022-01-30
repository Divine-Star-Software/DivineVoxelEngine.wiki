Divine Voxel Engine runs in four separate contexts. Them being:
- Main Thread
- World Thread 
- Mesh Builder Thread
- Fluid Mesh Builder Thread

It must be imported and initialized in each. 

## Main Thread Initialization

This is the basic initialization for the main thread:

```ts
import { DivineVoxelEngine } from "../../out/Core/DivineVoxelEngine.js";

(async()=>{
const DVE = new DivineVoxelEngine();

//Before the babylon.js scene is created run:
await DVE.$INIT({
 worldWorkerPath: "../../../js/World1/World/index.js",
 builderWorkerPath: "../../../js/Shared/Builder/builder.js",
 fluidBuilderWorkerPath: "../../../js/Shared/FluidBuilder/fluidbuilder.js",
});

//After the babylon.js scene is created run:
await DVE.$SCENEINIT({ scene: scene });
})();

```
First, you import Divine Voxel Engine then create the object itself. Then you run the **$INIT** function and pass it the location of the worker scripts for each context. Right now the path is relative to the scripts that receive them. 
Then after your Babylon.js scene is set up you pass the scene in the **$SCENEINIT** function. 

## World Thread Initialization

This is the basic initialization for the world thread:

```ts
import { DivineVoxelEngineWorld } from "../../../out/World/DivineVoxelEngineWorld.js";

const DVEW = new DivineVoxelEngineWorld(self as any);

//register your textures
//register your voxels

//on init done function
const start = () => {
}

(async () => {
 await DVEW.$INIT({
  onReady: start,
  onMessage: (message: string, data: any[]) => {},
 });
})();

```
First, you import and create Divine Voxel Engine World. Then you register all your textures than your voxels. Then you can run **$INIT**. 
You must pass it a start function to run once it is done, and a function to receive custom messages from the main thread. 

If you need to do more stuff after initialization make sure to wrap it an async function and wait for it to be done.

## Mesh Builder Thread Initialization

This is the basic initialization for the mesh builder thread:

```ts
import { DivineVoxelEngineBuilder } from "../../../out/Builder/DivineVoxelEngineBuilder.js";

const DVEB = new DivineVoxelEngineBuilder();

//register your custom shapes

DVEB.$INIT((self as any));
```
First, you import Divine Voxel Engine Builder then you can register your custom voxel shapes. Then you must run **$INIT**. 

## Fluid Mesh Builder Thread Initialization

This is the basic initialization for the fluid mesh builder thread:

```ts
import {DivineVoxelEngineFluidBuilder} from "../../../out/Builder/FluidBuilder/DivineVoxelEngineFluidBuilder.js";

const DVEFB = new DivineVoxelEngineFluidBuilder();

//register custom fluid voxel shapes

DVEFB.$INIT((self as any));
```
First, you import Divine Voxel Engine Fluid Builder then you can register your custom fluid voxel shapes. Then you must run **$INIT**. 
