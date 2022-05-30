To register voxels for the engine you must register their `VoxelData` in the `DVEW` and `DVEP` thread and also register their `VoxelBuilderThreadObject` objects in the `DVEB` thread. `DVEP`, `DVEW`, and `DVEB` have a `voxelManager` object that has either a `registerVoxelData` or `registerVoxel` function.

## Register Voxels For `DVEP` and `DVEW`: 

```ts
//types
import type { DivineVoxelEngineWorld } from "../../../dist/World/DivineVoxelEngineWorld.js"; //voxels
//voxels
import { DebugBoxVoxelData } from "../Voxels/Solid/DebugBox/DebugBox.voxel.data.js";

export function RegisterVoxels(DVEW: DivineVoxelEngineWorld | DivineVoxelEnginePropagation) {
 DVEW.voxelManager.registerVoxelData(DebugBoxVoxelData);
}
```

## Register Voxels For `DVEB`:

```ts
//types
import type { DivineVoxelEngineBuilder } from "../../../dist/Builder/DivineVoxelEngineBuilder.js"; //voxels
//voxels
import { DebugBoxVoxelBuilderThread } from "../../Shared/Voxels/Solid/DebugBox/DebugBox.voxel.builder.js";

export function RegisterVoxelsForBuilderThread(DVEB: DivineVoxelEngineBuilder) {
 DVEB.voxelManager.registerVoxel(DebugBoxVoxelBuilderThread);
}
```

