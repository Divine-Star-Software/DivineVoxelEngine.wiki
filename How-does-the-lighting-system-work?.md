> ## How do I use it?

The lighting system is enabled by default. If you just want to use it just generate the chunks using the **paintVoxel** function specified in World Data. This will create the right type of data for the light system to work. Also to make a voxel a light source just add it to its data. 

If you want to do things manually check out: [Manual Light Propagation](https://github.com/Divine-Star-Software/DivineVoxelEngine/wiki/Manual-Light-Propagation)

## How do I define the Voxel Light?

All light values are stored as a single number and encoded/decoded using bitwise logic. 

Index 0 - 3 of the bits is for sunlight, 4 - 8 is for red light, 9 - 12 is for green light, 13 - 16 is for blue light.

```ts
//Note index 0 is on the farthest right.
const fullSunLight = 0b0000_0000_0000_1111;
const fullRGBLight = 0b1111_1111_1111_0000;
const blueRGBLight = 0b1111_0000_0000_0000;
const greenRGBLight = 0b0000_1111_0000_0000;
const redRGBLight = 0b0000_0000_1111_0000;
```

Each light type has a max value of 15. 

## How does it work internally?

If you were curious about how the lighting system works this page will go over the algorithms used and the "painting" of the chunk mesh.  

No solid voxels hold a light value (unless defined as a light source). Only air, fluid, magma, and flora voxels hold a light value.
Air is needed to propagate light through the world. 

Air is the only voxel allowed a palette id of zero.

When creating the actual shading for each voxel the voxels that hold light values are checked around each face and the levels are compared to form a light level for each vertex of the face. 



Breadth-First Search for a 3D array is used for the propagation, removal, and update algorithm. It is actually an implementation of the algorithms discussed in these posts:
- [Reddit: Fast Flood Fill In A Voxel Game: Part 1](https://www.reddit.com/r/gamedev/comments/2iru8i/fast_flood_fill_lighting_in_a_blocky_voxel_game/)
- [Reddit: Fast Flood Fill In A Voxel Game: Part 2](https://www.reddit.com/r/gamedev/comments/2k7gxt/fast_flood_fill_lighting_in_a_blocky_voxel_game/)

_Please note that these posts were reposted on Reddit from the author's blog site which is no longer live._

So, the algorithm is not my design but the TypeScript port of it was all done by me.

Instead of going into too much more depth, I will just post the code for each algorithm. I will also post the code for the LightByte helper class which does all the bit-wise logic. Also, please note that I did not use a queue like the examples in the posts above did. Instead, I used an array that in JavaScript can function as a queue. And for the actual logic of the operations of comparing and setting the light values check the LightByte class. 

And finally, the biggest difference between my implementation and those discussed is that all voxel data is stored in the same 3d array for each chunk. The author stored the light values in a 3d array and the voxels in a flat array. I decided to not go with that implementation and instead go with using air instead of a whole separate 3d array. All voxel data is stored as a single number. The first 16 bits are for the light values and the last 16 are for the palette id.

## RGB Light Propagation & Removal

```ts
import { PositionMatrix } from "Meta/Util.types";
import { IlluminationManager } from "../IlluminationManager";

export function runRGBFloodFill(this: IlluminationManager) {

 while (this._RGBlightUpdateQue.length != 0) {
  const node = this._RGBlightUpdateQue.shift();
  if (!node) {
   break;
  }
  const x = node[0];
  const y = node[1];
  const z = node[2];
  const sl = this.DVEW.worldData.getLight(x, y, z);

  const n1 = this.DVEW.worldData.getLight(x - 1, y, z);
  if (n1 > -1 && this.lightByte.isLessThanForRGBAdd(n1, sl)) {
   this._RGBlightUpdateQue.push([x - 1, y, z]);
   this.DVEW.worldData.setLight(
    x - 1,
    y,
    z,
    this.lightByte.getMinusOneForRGB(sl)
   );
   this.DVEW.worldData.addToRebuildQue(x - 1, y, z, "all");
  }

  const n2 = this.DVEW.worldData.getLight(x + 1, y, z);
  if (n2 > -1 && this.lightByte.isLessThanForRGBAdd(n2, sl)) {
   this._RGBlightUpdateQue.push([x + 1, y, z]);
   this.DVEW.worldData.setLight(
    x + 1,
    y,
    z,
    this.lightByte.getMinusOneForRGB(sl)
   );
   this.DVEW.worldData.addToRebuildQue(x + 1, y, z, "all");
  }

  const n3 = this.DVEW.worldData.getLight(x, y, z - 1);
  if (n3 > -1 && this.lightByte.isLessThanForRGBAdd(n3, sl)) {
   this._RGBlightUpdateQue.push([x, y, z - 1]);
   this.DVEW.worldData.setLight(
    x,
    y,
    z - 1,
    this.lightByte.getMinusOneForRGB(sl)
   );
   this.DVEW.worldData.addToRebuildQue(x, y, z - 1, "all");
  }

  const n4 = this.DVEW.worldData.getLight(x, y, z + 1);
  if (n4 > -1 && this.lightByte.isLessThanForRGBAdd(n4, sl)) {
   this._RGBlightUpdateQue.push([x, y, z + 1]);
   this.DVEW.worldData.setLight(
    x,
    y,
    z + 1,
    this.lightByte.getMinusOneForRGB(sl)
   );
   this.DVEW.worldData.addToRebuildQue(x, y, z + 1, "all");
  }

  const n5 = this.DVEW.worldData.getLight(x, y - 1, z);
  if (n5 > -1 && this.lightByte.isLessThanForRGBAdd(n5, sl)) {
   this._RGBlightUpdateQue.push([x, y - 1, z]);
   this.DVEW.worldData.setLight(
    x,
    y - 1,
    z,
    this.lightByte.getMinusOneForRGB(sl)
   );
   this.DVEW.worldData.addToRebuildQue(x, y - 1, z, "all");
  }

  const n6 = this.DVEW.worldData.getLight(x, y + 1, z);
  if (n6 > -1 && this.lightByte.isLessThanForRGBAdd(n6, sl)) {
   this._RGBlightUpdateQue.push([x, y + 1, z]);
   this.DVEW.worldData.setLight(
    x,
    y + 1,
    z,
    this.lightByte.getMinusOneForRGB(sl)
   );
   this.DVEW.worldData.addToRebuildQue(x, y + 1, z, "all");
  }
 }
 
}

export function runRGBFloodFillAt(
 this: IlluminationManager,
 x: number,
 y: number,
 z: number
) {
 this._RGBlightUpdateQue.push([x, y, z]);

 this.runRGBFloodFill();
}

export function runRGBFloodRemoveAt(
 this: IlluminationManager,
 removeVoxel: boolean,
 x: number,
 y: number,
 z: number
) {
 this._RGBlightRemovalQue.push([x, y, z]);
 if (removeVoxel) {
  this.runRGBFloodRemove({ x: x, y: y, z: z });
 } else {
  this.runRGBFloodRemove();
 }
}
export function runRGBFloodRemove(
 this: IlluminationManager,
 lightSource?: PositionMatrix
) {
 while (this._RGBlightRemovalQue.length != 0) {
  const node = this._RGBlightRemovalQue.shift();
  if (!node) {
   break;
  }

  const x = node[0];
  const y = node[1];
  const z = node[2];
  const sl = this.DVEW.worldData.getLight(x, y, z);
  const n1 = this.DVEW.worldData.getLight(x - 1, y, z);

  if (n1 > 0 && this.lightByte.isLessThanForRGBRemove(n1, sl)) {
   this._RGBlightRemovalQue.push([x - 1, y, z]);
  } else {
   if (n1 > 0) {
    if (this.lightByte.isGreaterOrEqualThanForRGBRemove(n1, sl)) {
     this._RGBlightUpdateQue.push([x - 1, y, z]);
    }
   }
  }

  const n2 = this.DVEW.worldData.getLight(x + 1, y, z);
  if (n2 > 0 && this.lightByte.isLessThanForRGBRemove(n2, sl)) {
   this._RGBlightRemovalQue.push([x + 1, y, z]);
  } else {
   if (n2 > 0) {
    if (this.lightByte.isGreaterOrEqualThanForRGBRemove(n2, sl)) {
     this._RGBlightUpdateQue.push([x + 1, y, z]);
    }
   }
  }

  const n3 = this.DVEW.worldData.getLight(x, y, z - 1);
  if (n3 > 0 && this.lightByte.isLessThanForRGBRemove(n3, sl)) {
   this._RGBlightRemovalQue.push([x, y, z - 1]);
  } else {
   if (n3 > 0) {
    if (this.lightByte.isGreaterOrEqualThanForRGBRemove(n3, sl)) {
     this._RGBlightUpdateQue.push([x, y, z - 1]);
    }
   }
  }

  const n4 = this.DVEW.worldData.getLight(x, y, z + 1);
  if (n4 > 0 && this.lightByte.isLessThanForRGBRemove(n4, sl)) {
   this._RGBlightRemovalQue.push([x, y, z + 1]);
  } else {
   if (n4 > 0) {
    if (this.lightByte.isGreaterOrEqualThanForRGBRemove(n4, sl)) {
     this._RGBlightUpdateQue.push([x, y, z + 1]);
    }
   }
  }

  const n5 = this.DVEW.worldData.getLight(x, y - 1, z);
  if (n5 > 0 && this.lightByte.isLessThanForRGBRemove(n5, sl)) {
   this._RGBlightRemovalQue.push([x, y - 1, z]);
  } else {
   if (n5 > 0) {
    if (this.lightByte.isGreaterOrEqualThanForRGBRemove(n5, sl)) {
     this._RGBlightUpdateQue.push([x, y - 1, z]);
    }
   }
  }

  const n6 = this.DVEW.worldData.getLight(x, y + 1, z);

  if (n6 > 0 && this.lightByte.isLessThanForRGBRemove(n6, sl)) {
   this._RGBlightRemovalQue.push([x, y + 1, z]);
  } else {
   if (n6 > 0) {
    if (this.lightByte.isGreaterOrEqualThanForRGBRemove(n6, sl)) {
     this._RGBlightUpdateQue.push([x, y + 1, z]);
    }
   }
  }

  this.DVEW.worldData.setLight(x, y, z, 0);
  this.DVEW.worldData.addToRebuildQue(x, y, z, "all");
 }

 if (lightSource) {
  this.DVEW.worldData.setAir(lightSource.x, lightSource.y, lightSource.z, 0);
  this._RGBlightUpdateQue.push([lightSource.x, lightSource.y, lightSource.z]);
 }
}

```

## Sun Light Propgation & Removal

```ts
import { IlluminationManager } from "../IlluminationManager";
export function runSunLightRemoveAt(
 this: IlluminationManager,
 x: number,
 y: number,
 z: number
) {
 this._sunLightRemoveQue.push([x, y, z]);
 this.runSunLightRemove();
}
export function runSunLightRemove(this: IlluminationManager) {
 while (this._sunLightRemoveQue.length != 0) {
  const node = this._sunLightRemoveQue.shift();
  if (!node) {
   break;
  }

  const x = node[0];
  const y = node[1];
  const z = node[2];
  const sl = this.DVEW.worldData.getLight(x, y, z);

  const n1 = this.DVEW.worldData.getLight(x - 1, y, z);
  if (n1 > 0 && this.lightByte.isLessThanForSunRemove(n1, sl)) {
   this._sunLightRemoveQue.push([x - 1, y, z]);
  } else {
   if (n1 > 0) {
    if (this.lightByte.isGreaterOrEqualThanForSunRemove(n1, sl)) {
     this._sunLightUpdateQue.push([x - 1, y, z]);
    }
   }
  }

  const n2 = this.DVEW.worldData.getLight(x + 1, y, z);
  if (n2 > 0 && this.lightByte.isLessThanForSunRemove(n2, sl)) {
   this._sunLightRemoveQue.push([x + 1, y, z]);
  } else {
   if (n2 > 0) {
    if (this.lightByte.isGreaterOrEqualThanForSunRemove(n1, sl)) {
     this._sunLightUpdateQue.push([x + 1, y, z]);
    }
   }
  }

  const n3 = this.DVEW.worldData.getLight(x, y, z - 1);
  if (n3 > 0 && this.lightByte.isLessThanForSunRemove(n3, sl)) {
   this._sunLightRemoveQue.push([x, y, z - 1]);
  } else {
   if (n3 > 0) {
    if (this.lightByte.isGreaterOrEqualThanForSunRemove(n1, sl)) {
     this._sunLightUpdateQue.push([x, y, z - 1]);
    }
   }
  }

  const n4 = this.DVEW.worldData.getLight(x, y, z + 1);
  if (n4 > 0 && this.lightByte.isLessThanForSunRemove(n4, sl)) {
   this._sunLightRemoveQue.push([x, y, z + 1]);
  } else {
   if (n4 > 0) {
    if (this.lightByte.isGreaterOrEqualThanForSunRemove(n1, sl)) {
     this._sunLightUpdateQue.push([x, y, z + 1]);
    }
   }
  }

  const n5 = this.DVEW.worldData.getLight(x, y - 1, z);
  if (n5 > 0 && this.lightByte.sunLightCompareForDownSunRemove(n5, sl)) {
   this._sunLightRemoveQue.push([x, y - 1, z]);
  } else {
   if (n5 > 0) {
    if (this.lightByte.isGreaterOrEqualThanForSunRemove(n1, sl)) {
     this._sunLightUpdateQue.push([x, y - 1, z]);
    }
   }
  }

  const n6 = this.DVEW.worldData.getLight(x, y + 1, z);
  if (n6 > 0 && this.lightByte.isLessThanForSunRemove(n6, sl)) {
   this._sunLightRemoveQue.push([x, y + 1, z]);
  } else {
   if (n6 > 0) {
    if (this.lightByte.isGreaterOrEqualThanForSunRemove(n1, sl)) {
     this._sunLightUpdateQue.push([x, y + 1, z]);
    }
   }
  }
  this.DVEW.worldData.setLight(x, y, z, this.lightByte.removeSunLight(sl));
 }
 this.runSunLightUpdate();
}

export function runSunLightUpdate(this: IlluminationManager) {
 while (this._sunLightUpdateQue.length != 0) {
  const node = this._sunLightUpdateQue.shift();
  if (!node) {
   break;
  }
  const x = node[0];
  const y = node[1];
  const z = node[2];
  const sl = this.DVEW.worldData.getLight(x, y, z);

  const n1 = this.DVEW.worldData.getLight(x - 1, y, z);
  if (n1 > -1 && this.lightByte.isLessThanForSunAdd(n1, sl)) {
   this._sunLightUpdateQue.push([x - 1, y, z]);
   this.DVEW.worldData.setLight(
    x - 1,
    y,
    z,
    this.lightByte.getMinusOneForSun(sl)
   );
  }

  const n2 = this.DVEW.worldData.getLight(x + 1, y, z);
  if (n2 > -1 && this.lightByte.isLessThanForSunAdd(n2, sl)) {
   this._sunLightUpdateQue.push([x + 1, y, z]);
   this.DVEW.worldData.setLight(
    x + 1,
    y,
    z,
    this.lightByte.getMinusOneForSun(sl)
   );
  }

  const n3 = this.DVEW.worldData.getLight(x, y, z - 1);
  if (n3 > -1 && this.lightByte.isLessThanForSunAdd(n3, sl)) {
   this._sunLightUpdateQue.push([x, y, z - 1]);
   this.DVEW.worldData.setLight(
    x,
    y,
    z - 1,
    this.lightByte.getMinusOneForSun(sl)
   );
  }

  const n4 = this.DVEW.worldData.getLight(x, y, z + 1);
  if (n4 > -1 && this.lightByte.isLessThanForSunAdd(n4, sl)) {
   this._sunLightUpdateQue.push([x, y, z + 1]);
   this.DVEW.worldData.setLight(
    x,
    y,
    z + 1,
    this.lightByte.getMinusOneForSun(sl)
   );
  }

  const n5 = this.DVEW.worldData.getLight(x, y - 1, z);
  if (n5 > -1 && this.lightByte.isLessThanForSunAddDown(n5, sl)) {
   this._sunLightUpdateQue.push([x, y - 1, z]);
   this.DVEW.worldData.setLight(
    x,
    y - 1,
    z,
    this.lightByte.getSunLightForUnderVoxel(sl)
   );
  }

  const n6 = this.DVEW.worldData.getLight(x, y + 1, z);
  if (n6 > -1 && this.lightByte.isLessThanForSunAdd(n6, sl)) {
   this._sunLightUpdateQue.push([x, y + 1, z]);
   this.DVEW.worldData.setLight(
    x,
    y + 1,
    z,
    this.lightByte.getMinusOneForSun(sl)
   );
  }
 }
}

export function runSunLightUpdateAt(
 this: IlluminationManager,
 x: number,
 y: number,
 z: number
) {
 this._sunLightUpdateQue.push([x, y, z]);
 this.runSunLightUpdate();
}

```

## Light Byte 

The helper class for the bit logic of the lighting.

```ts
/**# Light Byte
 * ---
 * Used to decode light color info.
 */
export class LightByte {
 /**# Set Light Values
  * ---
  * Give an array of light values it will return an encoded light number.
  * @param values
  * @returns
  */
 setLightValues(values: number[]) {
  let value = (0 & ~(0xf << 0)) | (values[0] << 0);
  value = (value & ~(0xf << 4)) | (values[1] << 4);
  value = (value & ~(0xf << 8)) | (values[2] << 8);
  value = (value & ~(0xf << 12)) | (values[3] << 12);
  return value;
 }
 /**# Get Light Values
  * ---
  * Given an encoded light number it will return an array of its values.
  * - 0: Sun Light
  * - 1: Red Light
  * - 2: Green Light
  * - 3: Blue Light
  * @param value
  * @returns
  */
 getLightValues(value: number) {
  return [
   (value & (0x0f << 0)) >> 0,
   (value & (0x0f << 4)) >> 4,
   (value & (0x0f << 8)) >> 8,
   (value & (0x0f << 12)) >> 12,
  ];
 }
 /**# Is Less Than For RGB Remove
  * ---
  * Compares values for the RGB encoded light values.
  * Used for RGB light remove.
  * @param n1
  * @param n2
  * @returns
  */
 isLessThanForRGBRemove(n1: number, n2: number) {
  let r1 = (n1 & (0x0f << 4)) >> 4;
  let g1 = (n1 & (0x0f << 8)) >> 8;
  let b1 = (n1 & (0x0f << 12)) >> 12;
  let r2 = (n2 & (0x0f << 4)) >> 4;
  let g2 = (n2 & (0x0f << 8)) >> 8;
  let b2 = (n2 & (0x0f << 12)) >> 12;
  return r1 < r2 || g1 < g2 || b1 < b2;
 }
 /**# Is Less Than For RGB Add
  * ---
  * Compares values for the RGB encoded light values.
  * Used for RGB light add.
  * @param n1
  * @param n2
  * @returns
  */
 isLessThanForRGBAdd(n1: number, n2: number) {
  let r1 = ((n1 & (0x0f << 4)) >> 4) + 2;
  let g1 = ((n1 & (0x0f << 8)) >> 8) + 2;
  let b1 = ((n1 & (0x0f << 12)) >> 12) + 2;
  let r2 = (n2 & (0x0f << 4)) >> 4;
  let g2 = (n2 & (0x0f << 8)) >> 8;
  let b2 = (n2 & (0x0f << 12)) >> 12;
  return r1 <= r2 || g1 <= g2 || b1 <= b2;
 }
 /**# Is Greater Or Equal Than For RGB Remove
  * ---
  * Compares values for the RGB encoded light values.
  * Used for RGB light remove.
  * @param n1
  * @param n2
  * @returns
  */
 isGreaterOrEqualThanForRGBRemove(n1: number, n2: number) {
  let r1 = (n1 & (0x0f << 4)) >> 4;
  let g1 = (n1 & (0x0f << 8)) >> 8;
  let b1 = (n1 & (0x0f << 12)) >> 12;
  let r2 = (n2 & (0x0f << 4)) >> 4;
  let g2 = (n2 & (0x0f << 8)) >> 8;
  let b2 = (n2 & (0x0f << 12)) >> 12;
  return r1 >= r2 || g1 >= g2 || b1 >= b2;
 }

 /**# Get Minus One For RGB
  * ---
  * Returns the RGB light values minus one.
  * @param sl
  * @returns
  */
 getMinusOneForRGB(sl: number) {
  let r = ((sl & (0x0f << 4)) >> 4) - 1;
  if (r < 0) r = 0;
  let g = ((sl & (0x0f << 8)) >> 8) - 1;
  if (g < 0) g = 0;
  let b = ((sl & (0x0f << 12)) >> 12) - 1;
  if (b < 0) b = 0;

  let bv = 0;
  bv = (bv & ~(0xf << 4)) | (r << 4);
  bv = (bv & ~(0xf << 8)) | (g << 8);
  bv = (bv & ~(0xf << 12)) | (b << 12);
  return bv;
 }

 /**# Remove RGB Light
  * ---
  * Removes all RGB light from an encoded light value.
  * @param sl
  */
 removeRGBLight(sl: number) {
  let bv = sl;
  bv = (bv & ~(0xf << 4)) | (0 << 4);
  bv = (bv & ~(0xf << 8)) | (0 << 8);
  bv = (bv & ~(0xf << 12)) | (0 << 12);
  return bv;
 }

 /**# Get Full Sun Light
  * --
  * Alters the encoded light number passed to it to give it full sun light.
  * @param sl
  * @returns
  */
 getFullSunLight(sl: number) {
  return (sl & ~(0xf << 0)) | (0b1111 << 0);
 }

 /**# Is Less Than For Sun Add
  * ---
  * Used to calculate sun light addition.
  * Used to check all neighbors expect down.
  * @param n1
  * @param n2
  * @returns
  */
 isLessThanForSunAdd(n1: number, n2: number) {
  let sl1 = ((n1 & (0x0f << 0)) >> 0) + 2;
  let sl2 = (n2 & (0x0f << 0)) >> 0;
  return sl1 <= sl2;
 }
 /**# Is Less Than For Sun Add Down
  *
  * Used to calculate sun light addition.
  * Used to check only the down neighbor.
  * @param n1
  * @param n2
  * @returns
  */
 isLessThanForSunAddDown(n1: number, n2: number) {
  let sl1 = (n1 & (0x0f << 0)) >> 0;
  let sl2 = (n2 & (0x0f << 0)) >> 0;
  return sl1 < sl2;
 }
 /**# Get Sun Light For Under Voxel
  * ---
  * Gets the sun light value for sun light addition when setting the
  * down neighbor.
  * @param currentVoxel
  * @returns
  */
 getSunLightForUnderVoxel(currentVoxel: number) {
  let sl1 = (currentVoxel & (0x0f << 0)) >> 0;
  if (sl1 == 0b1111) {
   return (currentVoxel & ~(0xf << 0)) | (0b1111 << 0);
  } else {
   return (currentVoxel & ~(0xf << 0)) | (sl1-- << 0);
  }
 }
 /**# Get Minus One For Sun
  * ---
  * Returns the sun light level passed to it minus one.
  * Used for sun light addition on all neighbors expect the down one.
  * @param sl
  * @returns
  */
 getMinusOneForSun(sl: number) {
  let sun = ((sl & (0x0f << 0)) >> 0) - 1;
  if (sun < 0) sun = 0;
  return (sun & ~(0xf << 0)) | (sun << 0);
 }
 /**# Is Less Than For Sun Remove
  * ---
  * Compares two encoded light values sun light values.
  * Used for sun light removal.
  * @param n1
  * @param sl
  * @returns
  */
 isLessThanForSunRemove(n1: number, sl: number) {
  let s1 = (n1 & (0x0f << 0)) >> 0;
  let s2 = (sl & (0x0f << 0)) >> 0;
  return s1 < s2;
 }
 /**# Is Greater Or Equal Than For Sun Remove
  * ---
  * Compares two encoded light values sun light values.
  * Used for sun light removal.
  * @param n1
  * @param sl
  * @returns
  */
 isGreaterOrEqualThanForSunRemove(n1: number, sl: number) {
  let s1 = (n1 & (0x0f << 0)) >> 0;
  let s2 = (sl & (0x0f << 0)) >> 0;
  return s1 >= s2;
 }
 /**# Sun Light Compare For Down Sun Remove
  * ---
  * Compares two encoded light values sun light values.
  * Used for sun light removal in the downward direction only.
  * @param n1
  * @param sl
  * @returns
  */
 sunLightCompareForDownSunRemove(n1: number, sl: number) {
  let s2 = (sl & (0x0f << 0)) >> 0;
  if (s2 == 0b1111) return true;
  let s1 = (n1 & (0x0f << 0)) >> 0;
  return s1 < s2;
 }
 /**# Remove Sun Light
  * ---
  * Removes the sun light from a light encoded value.
  * @param sl
  * @returns
  */
 removeSunLight(sl: number) {
  return (sl & ~(0xf << 0)) | (0 << 0);
 }
}

```


