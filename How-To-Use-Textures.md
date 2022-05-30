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
  let topUV = DVEB.textureManager.getTextureUV("solid", "debug", "top");
```

You have to populate the UV template for the given chunk in each voxel builder thread object process function. 
Here is an example:
```ts
export const DebugBoxVoxelBuilderThread: VoxelBuilderThreadObject = {
 data: DebugBoxVoxelData,
 trueShapeId: 1,
 hooks: {},
 process (data, DVEB) {
  let topUV = DVEB.textureManager.getTextureUV("solid", "debug", "top");
  let bottomUV = DVEB.textureManager.getTextureUV("solid", "debug", "bottom");
  let northUV = DVEB.textureManager.getTextureUV("solid", "debug", "north");
  let southUV = DVEB.textureManager.getTextureUV("solid", "debug", "south");
  let eastUV = DVEB.textureManager.getTextureUV("solid", "debug", "east");
  let westUV = DVEB.textureManager.getTextureUV("solid", "debug", "west");

  if (data.exposedFaces[0]) {
   data.uvTemplate.push(topUV);
  }
  if (data.exposedFaces[1]) {
   data.uvTemplate.push(bottomUV);
  }
  if (data.exposedFaces[2]) {
   data.uvTemplate.push(westUV);
  }
  if (data.exposedFaces[3]) {
   data.uvTemplate.push(eastUV);
  }
  if (data.exposedFaces[4]) {
   data.uvTemplate.push(northUV);
  }
  if (data.exposedFaces[5]) {
   data.uvTemplate.push(southUV);
  }
  data.shapeTemplate.push(this.trueShapeId);
  data.shapeStateTemplate.push(0);
  DVEB.voxelHelper.processVoxelLight(data, this.data);
 }
}
```

This information will be sent to the mesher and used to will be used to generate the correct mesh. 

So, depending on the actual number of faces of the voxel you may have to add more or less UVS. 

