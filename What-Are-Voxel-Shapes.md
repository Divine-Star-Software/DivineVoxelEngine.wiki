Voxel shapes are objects that produce mesh data from a chunk template which is produced from the **ChunkProccessor**. Mesh data is essentially the raw data for the 3d geometry and colors for the model that appears. The voxel shape has control over how the voxel is represented given the data from the template. 

For instance, in the Box voxel shaps the way the class checks to see what faces are exposed and adds the needed faces. Then it gets the raw light data calculated by the `World` thread to produce the actually light gradient that appears. This of course can be all overridden in your own shape functions to produce any effect you would like. 

To see more about Voxel Shapes please see: [Crueat Custom Voxel Shape](/Divine-Star-Software/DivineVoxelEngine/wiki/Create-Custom-Voxel-Shape)

This will go over all you need to know about creating your own voxel shape. 
