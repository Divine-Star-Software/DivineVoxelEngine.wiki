A `VoxelShape` is an object that turns the template data generated from a `VoxelConstructor` into an actual chunk mesh. 

A `VoxelShape` has an `id` and one function called `build`. The `build` function gets passed the `VoxelMesher`. It makes it easy to take the templated data and generate an actual mesh from it. 

Here is an example of creating a simple box. 

```ts
export const BoxVoxelShape: VoxelShape = {
 id: "#dve_box",
 build(mesher) {
  mesher.quad.setDimensions(1, 1);
  let animationState = 0;
  if (mesher.data.getSubstance() == "#dve_flora") {
   animationState = 3;
  }
  if (mesher.templateData.loadIn("top").isExposed()) {
   mesher.quad
    .setDirection("top")
    .updatePosition(0.5, 1, 0.5)
    .addData(4, animationState)
    .create();
  }
  if (mesher.templateData.loadIn("bottom").isExposed()) {
   mesher.quad
    .setDirection("bottom")
    .updatePosition(0.5, 0, 0.5)
    .addData(4, animationState)
    .create();
  }
  if (mesher.templateData.loadIn("east").isExposed()) {
   mesher.quad
    .setDirection("east")
    .updatePosition(1, 0.5, 0.5)
    .addData(4, animationState)
    .create();
  }
  if (mesher.templateData.loadIn("west").isExposed()) {
   mesher.quad
    .setDirection("west")
    .updatePosition(0, 0.5, 0.5)
    .addData(4, animationState)
    .create();
  }
  if (mesher.templateData.loadIn("south").isExposed()) {
   mesher.quad
    .setDirection("south")
    .updatePosition(0.5, 0.5, 0)
    .addData(4, animationState)
    .create();
  }
  if (mesher.templateData.loadIn("north").isExposed()) {
   mesher.quad
    .setDirection("north")
    .updatePosition(0.5, 0.5, 1)
    .addData(4, animationState)
    .create();
  }
 },
};

```


