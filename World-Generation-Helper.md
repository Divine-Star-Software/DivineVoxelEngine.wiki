The World Generation class holds important classes and functions to help with things like lighting, voxel palettes, and generating the properly formatted world data. Though you only need to work with it if you are doing things manually.

It's important classes and functions:

| Property | Info | 
| --- | --- |
| Illumination Manager | Handles running the light propagation algorithms. |
| Voxel Palette Manager | Handles working with voxel palettes. |
| Chunk Data Helper | Helps with processing new chunk data. |
| getBlankChunk | Returns a blank chunk data object. |
| paintVoxel | Given the voxel palette id it will produce the needed bit encoded value for the chunk data. |