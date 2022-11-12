In order to use textures, you must follow some guidelines. 

Each texture must be the same width and height. That is the limitation of the 2d Texture Array buffer. 

To set the width and height for your textures you can pass this to the `$INIT` function for the main engine:
```ts
await DVER.$INIT({
 worldWorkerPath: worldWorker,
 builderWorkerPath: builderWorkers,
 propagationWorker: propagationWorkers,
 textureOptions : {
     width : 32,
     height : 32
 }
});
```


After all of that, you must create your textures and store each of them in a folder. The name of the folder must be its id. 

Please see [Register Textures](/Divine-Star-Software/DivineVoxelEngine/wiki/Register-Textures) for more info.

After your textures are registered you can access the actual UV information from the `DVEB` thread to pass the actual UV data to the mesher.  

```ts
  let uv = builder.textureManager.getTextureUV("solid", "dreamlamp");
```

**In order to use the texture data you must cache it by using the hook `texturesRegistered`. After the hook is ran all texture data will be cleared.**

You have to populate the UV template for the given chunk in each voxel constructor thread object process function. 
Here is an example:
```ts
import type { VoxelConstructorObject } from "../../../../../out/Meta/index.js";
let uv = 0;
export const DreamLampVoxelConstructorThread: VoxelConstructorObject = {
 id: "dve:dreamlamp",
 hooks: {
  texturesRegistered: (builder) => {
   uv = builder.textureManager.getTextureUV("solid", "dreamlamp");
  },
 },
 process: function (data, builder) {
  if (data.exposedFaces[0]) {
   data.uvTemplate.push(uv);
   data.overlayUVTemplate.push(0, 0, 0, 0);
  }
  if (data.exposedFaces[1]) {
   data.uvTemplate.push(uv);
   data.overlayUVTemplate.push(0, 0, 0, 0);
  }
  if (data.exposedFaces[2]) {
   data.uvTemplate.push(uv);
   data.overlayUVTemplate.push(0, 0, 0, 0);
  }
  if (data.exposedFaces[3]) {
   data.uvTemplate.push(uv);
   data.overlayUVTemplate.push(0, 0, 0, 0);
  }
  if (data.exposedFaces[4]) {
   data.uvTemplate.push(uv);
   data.overlayUVTemplate.push(0, 0, 0, 0);
  }
  if (data.exposedFaces[5]) {
   data.uvTemplate.push(uv);
   data.overlayUVTemplate.push(0, 0, 0, 0);
  }

  builder.processor.processVoxelLight(data);
 },
};

```

This information will be sent to the mesher and used to will be used to generate the correct mesh. 

So, depending on the actual number of faces of the voxel you may have to add more or less UVS. 

Also in order to access overlay textures you must do this:

```ts
const overlayUV = builder.textureManager.getTextureUV("fluid", "foam", "top", true);
```
After that, you can populate the `overlayUVTemplate` with up to four different uvs. 
Just set them all to `0` if you do not want to add an overlay. 

