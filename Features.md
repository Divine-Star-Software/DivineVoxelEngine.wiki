These are the current features of the engine:

- Different voxel types and shapes.
- Chunk-based rendering and meshing.
- Multi-threaded mesh building.
- Ambient occlusion.
- Animated and connected textures.
- Custom shaders and shader effects.
- Vertical and horizontal chunks.

These are the features being worked on:

- Same voxel different colors
  - Set a color directly on voxel data. 
  - Options to create shade gradient with neighbors. 
- Pre-Baking Lighting system.
  - Flood fill lighting system for local sources.
  - Suppourt for different colored lights.
  - Sun light calculation for global illumanitation (like minecraft) 
- Dynamic Lighting system.
  - Uses Babylon.Js built in dyamic lights and shadow gen.
  - A way to create a sun light or dynamic light that follows the player. 
  - It will cast shadows. 
- One mesh mode
  - If the world does not need to update a lot all the worlds chunk meshes can be combined into one for each substance.
- World Data API - Easy way to create chunks and the needed data for it.
- Basic physics and collision detection. 
  - Working to develop some helper functions to determine what voxel the player is looking at or touching. 
  - Instead of using collision detection with the actual meshes it will calculate collision in the world thread. 
- Well written wiki with tutorials on how to do anything that you could possibably want.
- Saving the world data.