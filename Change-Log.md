6-8-2022
- Removed `DVEB` and `DVEP` threads and moved them into a thread called `DVEC` or `DivineVoxelEngineConstructor`. 
  - Reduced memory usage and start time by a lot.
  - This is a big breaking change but will be worth it. 

6-6-2022
- Added new objects to `UTIL`. 
  - `HeightByte` handles the reading and setting of chunk height map data.
  - `PositionByte` is used to store a voxel space position in one number. 
- Fixed bugs with `LightByte` removing sunlight when running an RGB light calculation. 
- Added new sun light example that shows cases in a world that represents the "worst-case scenario" meaning many world columns of vastly different heights. 
- Added to the `Queues` object is a queue to handle sunlight propagation for a world column. 
- Sunlight propagation starts at the relative max position of the world column. This means for any given world column it will start at the highest position of its immediate neighbors. 
- Changed the way chunks are stored in a region. Chunks are now stored in World Columns whose position hash is just the X/Z chunk coordinates. 
- Added functions to `DVEW` to build world columns and to fill world columns with empty chunks. 
- Added actual world bounds to the object `WorldBounds`. By default the X/Z range is infinite. 
- Height map is auto updated on `paintVoxel`, `requestVoxelAdd` and `requestVoxelRemove`. 
- `requestVoxelAdd` and `requestVoxelRemove` now return a promise. This means you can use `await` on them to wait for all light updates and chunk updates to be finished before doing anything else. 




5-19-2022
- Created functions in the `Matrix` and `MatrixCentralHub` to sync and release whole regions. 
- Added a new half box shape. 
- Transparent voxels are actually added to the template now. 
- Disabled back face culling for the fluid mesh and fixed rendering alpha issues. 
- Solid mesh can not have transparent pixels but it can have alpha pixels like the flora mesh. 
- Moved a lot of common code into the `UTIL` helper object. Such as grabbing the current worker and creating a promise that checks something on an interval.
- Added a new object to the `UTIL` object called `WorldBounds` that calculates voxel, chunk, and regions positions and keys. And replaced all code that was doing that with that object. 
- Redid all inter-thread communication with the new InterComm object on all threads. 
- Got rid of all classes and just used objects instead. 
- When you create a chunk with `WorldGeneration` it auto-created the `SharedArrayBuffer` for the chunk's voxel data.  
- Added a new property to chunks called `position` which is just a number array with the chunk's position. Used for easy access of its position for syncing/desyncing. 

5-13-2022
- Chunks are now built-in parallel. When you call `buildChunk` it sends it to a builder thread to be built. 
- When you call `setChunk` it will auto-sync the chunk's data in the builder thread. 
- Chunks are now stored inside a region object in the WorldMatrix. 
- Converted more class-based objects to just plain objects (VoxelByte, LightByte, InfoByte, and Flat3DArray). 
- Fixed the examples. The TextureManager was not being synced to the repo for some reason. 
- Still have a bit of clean-up work to do before I release Alpha 1.0 but other than that the engine is coming along very well. 

5-1-2022
- Started moving away from classes to just objects for certain things. Now you don't have to import a class and instantiate it to start the engine. You can just import the object directly and run its INIT function. 
- Started moving towards better multi-threading chunk processing by moving the responsibility of processing and meshing to the builder threads. This way chunks can be built in parallel. 
- Textures now must be registered in the Render thread and the data synced with the builder threads before any chunks can be built. 
- The VoxelInterface is now obsolete. Now there are types for each thread that a voxel needs to exist in. For instance, there is a specific TypeScript Type for an object that must be created and registered in the Builder thread for the voxel to be actually processed. All the new types reside in the same file as the VoxelInterace. The Builder thread and the World thread each have their own VoxelManager that registers and records these specific voxel types. Each voxel type does hold a reference to one common thing and that is the VoxelData. 
- When syncing voxel palette data to the WorldMatrix you must also supply the voxel palette record. This way the WorldMatrix can properly work by returning an array of strings from the record. The voxel palette just maps the concatenated voxel id and voxel state to a numeric value, which is its actual representation in the voxel data. The voxel palette record maps the concatenated voxel id and voxel state to an array of strings. The first string in the array is the voxel id and the second is the voxel state. This is to save on processing time from splitting the string. 





4-5-2022
- Renamed the class "DivineVoxelEngine" to "DivineVoxelEngineRender" and DVE to DVER. 
 - I did this because this part of the engine is only meant to run on the main thread of the browser and render through Babylon. 
- Added a new class called "DivineVoxelEngineServer" will fill out later but this is to run the engine on a server. 
 - It will kind of act the same as "DivineVoxelEngineRender" by tieing together all the threads.
- Created the first working demo for entities using "DivineVoxelEngineNexus" which is just an implementation of the Matrix. 

4-3-2022
- Started working on the Nexus which handles physics/entities
- Added a way to navigate through all the demos.
- Fixed up all the demos and moved all shared code into functions. 
- Started fixing up and organizing some of the core code.


3-5-2022
- Per Chunk Voxel Pallets will no longer be a thing. There will only be per-region and global voxel pallets. 
  - This will make it much easier to sync data between threads. 
- Added the Matrix and Matrix hub classes to connect shared chunk array data between multiple threads.
  - Now voxel data stored in chunks can be either a number array or an Uint32Array. 
- Fixed light gradient issues again. But still, need to fix the grading around light level 0 sources. 

2-28-2022
- All voxel data is now stored in a flat array. 
- Chunk bounds data is now stored in a single class called Chunk Bounds. 
- Replaced all 3d arrays with Flat3DArray

2-27-2022
- Fixed light gradient bugs. 
- Added a hook for voxels to run after all textures are registered. 
- Created a class to handle a flat array as a 3d array 
- Replaced voxel data with a flat array instead of a 3d array. 

2-1-2022

Taking a break from the engine for a while. Will just work on adding more examples and thinking deeply about a physics/interaction engine. 

1-30-2022
- Added a way to auto rebuild and do light updates when first creating a chunk or updating it. 
- Added regions. 
- Changed the light test demo world. 

1-29-2022
- Many more breaking changes happened but it was all for the better.
- Changed the way voxels are stored. All voxel data is stored in a single number in the chunk. 
   - The first 16 bits are for light data and the last 16 bits are for the palette id.
   - This reduced memory usage for 1000 chunks from 750 MB to 80 MB.
   - The max number of voxels and states then per palette is 65k. 
- Voxel Palettes are now all handled by the Voxel Palette manager.
- To help with encoding/decoding voxel data I made a new helper class called **Voxel Byte** which is like the class **Light Byte**.
- Added a way to auto-detect which chunks and substances need to be rebuilt. After running a light update or adding/removing a voxel you must run **runChunkRebuildQue** from the engine in the world thread.

1-28-2022
- Many breaking changes happened. The way voxel palettes work is a bit different now. 
- Per chunk voxel palettes were added and a helper class to make them easy to use as well. 
- Re-did how shaders are built. Still need to apply to flora, fluid, and magma shaders.
- Created a way to manage settings and sync them across all the contexts. 
- Added settings to disable AO, sunlight, RGB light, and voxels colors.

1-27-2022
- Created the sunlight removal algorithm. Updated sunlight test to include an example of it working.
- Updated voxel interface to add support for light sources.
- Moved RGB light and Sunlight into the same encoded value. Removing the need for the sunlight template.
- All light values are sent to the builders in the light template now. 
- Added the light update test world to test the process of updating light values when voxels are added or removed. 
- Updated wiki for the updated voxel interface and voxel shape types.

1-26-2022
- Re-wrote the RGB light propagation algorithm again now it is much faster and more accurate. 
- Added the RGB light removal algorithm.
- Wrote the sunlight propagation algorithm.
- Reworked how lighting is calculated for voxels and processed by the mesh builders.
  - All light values are stored in air and transparent voxels. Solid voxels now only store their colors.
- Created the Illumination Manager and Chunk Data Helper underneath the World Generation class. 
  - The illumination manager handles all the light adding/removing. 
  - The Chunk Data Helper processes chunk data for specific things. Such as filling it with air and creating a heightmap. 
- Moved all the test worlds and electron app contents into the electron folder and created a seperate NPM project for it.
- Removed electron as a dev-dependency. 
- Made first dist. version with rollup
- Published version few versions to NPM. 
- Created a stable release for people to use.
- Started work on the wiki and moved extra files to it.

1-23-2022
- Added a research file to save links and other important information.
- Added some stuff to the notes section.
- Did a temp fix for the fluid shader to make it ignore the light system.
- Started work on the wiki. 
- The shaders for fluid, flora, and magma materials need to be re-written for the light system. But will work on that soon. 

1-22-2022
- Wrote a new set of functions for World Data called getData and setData. They take any x,y,z and can get or insert any chunk.
- With testing, they reduced chunk build time by 20ms! With now an average of 20ms or so chunk building is really fast. 
- Chunk processor function was changed to use new commands and allow for the sunlight template. 
- Changed the voxel interface to have an only function that is called by the Chunk Processor. It is simply called "process".
  - In the function, the texture UV, AO light, RGB light, Sunlight, and Per Color voxel per face can be calculated. 
  - It is only called if the voxel is exposed. Meaning it has one face open to view. 
- Chunk templates now consist of 4 colors sets. Them being:
  - RGB Color
    - Default is white. Used to change the color of a voxel. 
  - RGB Light
    - Light from light sources. Such as a candle or a lamp.
  - Sun Light
    - Light is calculated by global illumination. 
    - Can be ignored in use for one dynamic light. 
      - Dynamic light has not been added yet but the materials are all updatable. 
      - Support is planned but will take more time. 
  - AO Light
    - Linear light levels are used for inter voxel shadows. 
 - May have an option to turn them off if they are not being used as they do consume more memory. 
 - Chunk size is now changeable via the WorldData class in the World thread. 
    - There are three variables in WorldData that are used to determine chunk size. 
    - They must be a power of 2. 
    - The variable names are: 
      - chunkXPow2 
      - chunkZPow2 
      - chunkYPow2 

1-21-2022
- Solid voxels no longer store a light level. All light levels are stored in an 'air' voxel.
- Air voxels have a palette id of -1. While the normal range for voxels is the positive side of a signed 32 bit int (2 billion or so).
- Light example has been updated with a brand new algorithm.
  - It populates the air around the light sourcre. From there each air voxel light level is the brightest neighbor minus 1.
  - Once an air voxel is set or updated its neighbors are check as well. 
    - It fills by y, x, then z. Broke up it into four quads around the light. 
  - If it encounters a solid block it stops filling air in that direction. So, if going along the z axis for the current x and y it will stop. 
  - But once it loops over the next layer on the y axis it can update an empty spaces that the light could wrap around into. 

1-19-2022
- Decided to add support for vertical chunks. Right now each chunk is 128 meters high. Might also try 64 tall chunks.
  - This is important to reduce the amount of time to update a big chunk. 
  - This was decided upon after implementing lighting gradients for the voxels. 
- Chunks are stored in a hash map of their x-z-y positions now.
- Created a new object to help decode light values called LightByte. 
- Added fps tracker for the demo worlds.

1-18-2022
- Started implementing the lighting system. Meshes use the color set called 'full colors' to colorize. 
- Added some effects for when the player is in the fluid for the world test. 
- Added new test world just for lighting.

1-17-2022
- Normals and facet data are no longer calculated or stored on all of the voxel meshes
- Implemented a new method for voxel picking for the player example. 

1-15-2022
- Added ocean test world.
- Fluid voxels are all made into the mesh.
- Fluid meshes are built in their own thread now. 
- Added back animations. All should work now. 
- Built out the shader builder and added magma material and mesh.

1-14-2022
- Flora and Fluid voxels are now separate meshes. 
  - Each chunk is built of at most 4 meshes.
- Each flora and fluid material has built-in shader effects that can be turned on or off. 
- Voxel can use strings for the shape id. 
- Voxel has control over its AO and light calc.


1-12-2022
- Voxel data is now stored in the chunk as a number. This number is used to access the real information about the voxel which is stored in something called a Voxel Palette.  
  - A voxel palette can either be "global" or "per-chunk". Global means there is one voxel palette at a given time for the world generation. While per-chunk means that the voxel palette is stored with the chunk data. 
  - Per chunk voxel palettes are good for Minecraft-type games where the world data is saved and may have voxels added on later.
  - Global voxel palettes are good for when the world data is not saved and everything is just generated. 
- A set of functions are being developed to make it easy to develop a voxel palette. They will be in a new class called "WorldGeneration" which is just meant to assist in generating data. 
- If you want to add a block now you have to do different things based on the voxel palette mode:
  - If it is global you must get the index number from the global voxel palette and insert that into the chunk voxel data. 
  - If it is per-chunk first you must check to see if the voxel palette id exists in the chunk palette and add it there if it does not exist. Then you get the index number from that which you will then insert into the chunk voxel data. 

The naming convection for voxels and their voxel palette states is as follows:

```ts
const voxleParentGroup = "dve";
const voxelName = "dreamstone";
const voxelid = `${voxleParentGroup}:${voxelName}`;
//create paletteid for default voxel state
const voxelPaletteIdDefault = `${voxelid}:default`;
//Add another states like this
const voxelState = `rotated`;
const voxelPaletteIdRotated = `${voxelid}:${voxelState}`;
```

1-10-2022 

- Focus of this project is now defined as building a voxel engine that handles rendering only.
  - There will be ways to handle world generation, players, game logic, and so on.
- Actual voxel data is stored as an array. The chunk itself is stored in a 3d array. 
  - The current structure for voxel data is not finalized but currently, the first index of the array will always be the voxel's id.  
- Support for different voxel types and shapes was finally added.
  - Shapes are defined in the mesh builder thread. They hold the information to build the actual voxel mesh. 
  - Voxels are defined in the world thread. They hold the basic template information such as the shape type and the texture indexes for the faces.
- Moved repeated complex logic into a shared function. 
- Decided to move liquids to their own mesh rather than including them in the chunk mesh.
- Greedy meshing is no longer being considered right now. 
  - Decided it was not worth it right now to add. The reason being this engine may be used to create voxel worlds with many different textures rather repetitive ones that can be easily combined.