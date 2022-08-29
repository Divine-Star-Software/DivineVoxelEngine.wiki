
To register voxels for the engine you must register their `VoxelData` in the `DVEW` thread and also register their `VoxelConstructorObject` objects in the `DVEC` thread. `DVEW` have a `voxelManager` object that has either a `registerVoxelData` or `registerVoxel` function.

## Register Voxels For  `DVEW`: 

```ts
//types
import type { DivineVoxelEngineWorld } from "../../../dist/World/DivineVoxelEngineWorld.js"; //voxels
//voxels
import { DebugBoxVoxelData } from "../Voxels/Solid/DebugBox/DebugBox.voxel.data.js";
export function RegisterVoxels(DVEW: DivineVoxelEngineWorld) {
 DVEW.voxelManager.registerVoxelData(DebugBoxVoxelData);
}
```

## Register Voxels For `DVEC`:

```ts
//types
import type { DivineVoxelEngineConstructor } from "../../../dist/Constructor/DivineVoxelEngineConstructor.js";
//voxels
import { DebugBoxVoxelConstructorThread } from "../../Shared/Voxels/Solid/DebugBox/DebugBox.voxel.object.js";
export function RegisterVoxelsForConstructor(DVEC: DivineVoxelEngineConstructor) {
 DVEC.voxelManager.registerVoxel(DebugBoxVoxelConstructorThread);
}
```

