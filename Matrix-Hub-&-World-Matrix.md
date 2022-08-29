In order for a thread to be able to access the chunk data, it must include and instantiate two classes called `MatrixHub` and `WorldMatrix`. 
The `MatrixHub` object has one method that needs to be added to the worker's onMessage event. That function is simply called `onMessage`. It will handle the messages from the `MatrixCentralHub`.

The `WorldMatrix` class is basically the same as `WorldData` but in a different thread. You can use it to access the chunk data the same as you would with that class. 

```ts
import { MatrixHub } from "../dist/Matrix/MatrixHub.js";
import { WorldMatrix } from "../dist/Matrix/WorldMatrix.js";

//returns voxel id and state id
WorldMatrix.getVoxel(0,0,0);
//returns the raw voxel data
WorldMatrix.getData(0,0,0);
//writes raw voxel data !! Dangerous to do this unless you know what you are doing. 
WorldMatrix.setData(0,0,0,0);
```
