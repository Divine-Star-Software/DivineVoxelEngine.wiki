Chunks are defined as a discrete area of the game world. They hold all the information for the voxels. 

Chunks are stored in World Columns. A World Column is just an XZ column of the world. So, for a world wtih a height of 256 and a chunk height of 16 there are 16 chunks per world column. 

Each chunk has it's own mesh when created. A for each the substances `solid`, `fluid`, `magma`, and `flora` a mesh is created.

Chunks are handled by the engine so you do not have to worry about creating them by hand.

To see more about creating and updating a chunk please see [Create Chunks](/Divine-Star-Software/DivineVoxelEngine/wiki/Create-Chunks).