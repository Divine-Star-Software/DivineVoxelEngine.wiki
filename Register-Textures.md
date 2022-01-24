Currently, the default texture size is 16x16. Texture size and creation are handled in the texture creator in the main thread. All textures must be the same size and be the same width and height. So if you want to change that you must alter the texture creator. 

To register a texture you must do the following:
```ts
export function RegisterTexutres(DVEW: DivineVoxelEngineWorld) {
 DVEW.textureManager.defineDefaultTexturePath("assets/textures");

 DVEW.textureManager.registerTexture("solid", {
  name: "Debug Texture",
  id: "debug",
  frames: 0,
  varations: {
   top: { frames: 0 },
   bottom: { frames: 0 },
   north: { frames: 0 },
   south: { frames: 0 },
   east: { frames: 0 },
   west: { frames: 0 },
  },
 });

 DVEW.textureManager.registerTexture("solid", {
  name: "Dream Stone Textures",
  id: "dreamstone",
  frames: 0,
  varations: {
   "grassy-top": { frames: 0 },
   "grassy-side": { frames: 0 },
  },
 });

 DVEW.textureManager.registerTexture("fluid", {
  name: "Liquid Dream Ether Texture",
  id: "liquid-dream-ether",
  frames: 0,
  varations: {
   still: {
    frames: 6,
    animKeys: [1, 2, 3, 4, 5, 6, 5, 4, 3, 2],
    globalFrameTime: 2,
   },
  },
 });

}

```
First, you must set the default asset path. You can specify other paths directly on each texture though. 
Then you run **registerTexture** from the Texture Manager. You must provide it the voxel substance type that the texture will be used for. 
Then its name, id, how many animation frames it has (must be greater than 1 if it is animated), if it is animated you must then provide its keys which is just an array index order for the frames of the animated texture. 

After all of that, you can supply it with variations. Varations exist in the same folder as the texture and can be used to create different versions of the same thing.

### File Structure 

The file structure for a texture is simple. The id of the texture is used to find its folder. The main texture must be named **default**. 
If it is animated then its name must be **default-1**. For each frame change the number at the end.
So what this would look like for an animated texture with no variations:

```console
liquid-dream-ether/default-1.png
liquid-dream-ether/default-2.png
liquid-dream-ether/default-3.png
```

For variations, you must name them the name of the variation. So if you had a variation named still that was animated it would be: 
```console
liquid-dream-ether/default.png
liquid-dream-ether/still-1.png
liquid-dream-ether/still-2.png
liquid-dream-ether/still-3.png
```

### Animations

Another thing to note about animations is that you have two options for setting delays for each frame. 

You can set **globalFrameTime** to set a delay for every frame.

Or you can provide **animKeyFrameTimes** which is an array of delay times for every keyframe. 


###  Texture Data
The current type definition for the texture data that is needed when registering is:
```ts
export type TextureAnimationData = {
    /**# Frames
  * If the texture has animation frames the number of frames must be set to the number
  * texture animatoin images. This number must be greater than 1.
  *
  * The number will be used to locate all the associated frames.
  *
  * Example: If you specify 3 frames for a texture with the ID **dreamstone** the folder would look like this:
  * - dreamstone/default-1.png
  * - dreamstone/default-2.png
  * - dreamstone/default-3.png
  */
 frames: number;
 /**# Anim Keys
  * If the texture is animated you must supply the anim key frames which
  * is just the order of the frames.
  */
 animKeys?: number[]; 
/**# Global Frame Time
 * ---
 * Specifies how many frames every anim key should be display. 
 */
 globalFrameTime ?: number,
 /**# Anim Key Frame Time
  * ---
  * If set globalFrameTime will be ignored. 
  * Specifies how many frames every anim should be displayed.
  * You must supply a number for every animKey.  
  */
 animKeyFrameTimes ?: number[]
}
export type TextureData = {
 /**# Name
  * The name of the texutre.
  */
 name: string;
 /**# ID
  * The id of the texture.
  * This will be used to locate the file.
  */
 id: string;
 /**# Path
  * If the texture is not in the default path specify it here.
  */
 path?: string;
 /**# Varations
  * The name of the texture must be default with the folder being its ID.
  * Variations allow you to add variations to the same texture.
  *
  * If you add a variation of "grassy-top" you must you include in the
  * folder of the texture one with the name 'grassy-top'.
  *
  * So the files in that folder would be for a texture with the ID **dreamstone**
  * - dreamstone/default.png
  * - dreamstone/grassy-top.png
  */
 varations?: Record<string, TextureAnimationData>;
}
& TextureAnimationData
;
```



