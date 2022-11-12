After you have created your custom voxel shape you can register it likes this:
```ts
import type { DivineVoxelEngineBuilder } from "dve/Constructor/DivneVoxelEngineConstructor.js";
//shapes
import { BoxVoxelShape } from "../default/Box/Box.voxel.shape.js";

export function RegisterDShapes(DVEC: DivneVoxelEngineConstructor) {
 DVEC.builder.shapeManager.registerShape(BoxVoxelShape);
}

```

