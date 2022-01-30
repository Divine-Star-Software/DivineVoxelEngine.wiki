Regions are collections of chunks. By default, they are defined as an area of 512x512x256. Or about 2000 chunks if chunks are 16x16x128. 

This is to help manage all the data and create an easy to save all the data. 

Regions like chunks can have their own voxel palette. 

However, unlike chunks, you don't have to work with regions directly. If you set or get a chunk it will detect what region it is in and add it automatically. 
 