After you have created your custom voxel shape you can register it likes this:
```ts
import type { DivineVoxelEngineBuilder } from "../../DivineVoxelEngineBuilder.js";
//shapes
import { BoxVoxelShape } from "../default/Box/Box.voxel.shape.js";

export function RegisterDShapes(DVEB: DivineVoxelEngineBuilder) {
 DVEB.shapeManager.registerShape(BoxVoxelShape);

}

```

