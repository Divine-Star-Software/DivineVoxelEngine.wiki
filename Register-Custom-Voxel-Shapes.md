After you have created your custom voxel shape you can register it likes this:
```ts
import type { ShapeHelperInterface } from "Meta/Builder/Shapes/ShapeHelper.interface";
import { FullBoxDiagonalIntersection } from "../default/DiagonalIntersection/FullBoxDiagonalIntersection.voxe.shape.js";
import { BoxVoxelShape } from "../default/Box/Box.voxel.shape.js";
import type { ShapeManager } from "../ShapeManager";

export function RegisterDefaultShapes(shpaeManager : ShapeManager,shapeHelper : ShapeHelperInterface) {
    const boxVoxel = new BoxVoxelShape(shapeHelper);
    shpaeManager.registerShape(boxVoxel); 
    const fullBoxDiagonalIntersection = new FullBoxDiagonalIntersection(shapeHelper);
    shpaeManager.registerShape(fullBoxDiagonalIntersection);
}
```

You simply import your voxel shape, create a new instance of it and pass it the **ShapeHelper** object. From there you call **registerShape** from the **ShapeManager** class to register it.