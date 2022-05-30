You can use your custom voxel shape by simply using its ID exactly like the built-in default shapes:

```ts
export const DreamGrassVoxelData: VoxelData ={
    name: "Dream Grass ",
    shapeId: "FullBoxDiagonalIntersection",
    id: "dve:dreamgrass",
    substance: "flora",
    defaultState: ["dve:dreamgrass", 0],
   };
```

The true shape Id will be automatically set after the shapes are all registered. 

To get another shapedId you can use the function `getShapeId` from the `shapeManager` in the `DVEB` thread. 

```ts
DVEB.shapeManager.getShapeId("FullBoxDiagonalIntersection");
```

