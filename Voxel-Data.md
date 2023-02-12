```ts
 DVEW.voxelManager.registerVoxelData([
  //util
  {
   id: "dve_debugbox",
   tags: [
    ["#dve_substance", "#dve_solid"],
    ["#dve_shape_id", "#dve_box"],
    ["#dve_is_light_source", true],
    ["#dve_light_value", [15, 15, 15]],
    ["#dve_collider_id", "#dve_box"],
    ["#dve_check_collisions", true],
    ["#dve_material", "stone"],
   ],
  },
);
```

## Default Tags
|Tag| Type| Info|
|---|---|---|
| `#dve_substance` | string | The substance id of the voxel. |
| `#dve_shape_id` | string | The shape id of the voxel. |
| `#dve_is_light_source` | boolean | If set to true the voxel will be treated as a light source. |
| `#dve_light_value` | number[] | A 3-number array that specifies the voxel's light value. |
| `#dve_collider_id` | string | The collider id of the voxel. |
| `#dve_check_collisions` | boolean | If set to true the physics plug-in will check collisions for this voxel. |
| `#dve_material` | string | A string that defines the voxel's material. |
| `#dve_is_rich ` | boolean | If set to true the voxel will be treated as a data-rich voxel. |
| `#dve_hardness ` | number | A number to denote the hardness of the voxel.|




