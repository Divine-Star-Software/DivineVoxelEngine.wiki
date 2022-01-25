In order to use textures, you must follow some guidelines. 

Each texture must be the same width and height. That is the limitation of the 2d Texture Array buffer. 

To set the width and height for your textures you can pass this to the $INIT function for the main engine:
```ts
await DVE.$INIT({
 worldWorkerPath: "../../../js/World1/World/index.js",
 builderWorkerPath: "../../../js/Shared/Builder/builder.js",
 fluidBuilderWorkerPath: "../../../js/Shared/FluidBuilder/fluidbuilder.js",
 textureOptions : {
     width : 32,
     height : 32
 }
});
```
The main engine also has a **reStart** function which you can pass the same options (minus the worker info) to change the size of textures and other things on the fly.



After all of that, you must create your textures and store each of them in a folder. The name of the folder must be its id. 

Please see [Register Textures](/Divine-Star-Software/DivineVoxelEngine/wiki/Register-Textures) for more info.

After your textures are registered you can access the actual UV information from within each voxel. 

```ts
  let topUV = this.voxelHelper.textureManager.getTextureUV(
   "solid",
   "dreamstone",
   "grassy-top"
  );
```

You have to populate the UV template for the given chunk in each voxel process function. 
Here is an example:
```ts
 process(data: VoxelProcessData): void {
  let topUV = this.voxelHelper.textureManager.getTextureUV(
   "solid",
   "dreamstone",
   "grassy-top"
  );
  let bottomUV = this.voxelHelper.textureManager.getTextureUV(
   "solid",
   "dreamstone"
  );
  let sideUV = this.voxelHelper.textureManager.getTextureUV(
   "solid",
   "dreamstone",
   "grassy-side"
  );

  if (data.exposedFaces[0]) {
   data.uvTemplate.push(topUV);
  } else {
   sideUV = bottomUV;
  }
  if (data.exposedFaces[1]) {
   data.uvTemplate.push(bottomUV);
  }
  if (data.exposedFaces[2]) {
   data.uvTemplate.push(sideUV);
  }
  if (data.exposedFaces[3]) {
   data.uvTemplate.push(sideUV);
  }
  if (data.exposedFaces[4]) {
   data.uvTemplate.push(sideUV);
  }
  if (data.exposedFaces[5]) {
   data.uvTemplate.push(sideUV);
  }

  data.shapeTemplate.push(this.trueShapeId);
  this.voxelHelper.processVoxelLight(data, this);
  return;
 }
```

This information will be sent to the builder worker and applied to the actual Voxel Shape. 

So, depending on the actual shape of the voxel you may have to add more or less UVS. 

