```ts

DVEC.voxelManager.registerVoxel(
[
   DVEC.voxelManager.defaults.box.simple("dve_debugbox", {
   top: ["#dve_solid", "debug", "top"],
   bottom: ["#dve_solid", "debug", "bottom"],
   north: ["#dve_solid", "debug", "north"],
   south: ["#dve_solid", "debug", "south"],
   east: ["#dve_solid", "debug", "east"],
   west: ["#dve_solid", "debug", "west"],
  }),
   DVEC.voxelManager.defaults.box.simple("dve_dataholder", ["#dve_solid", "data-holder", "front"]),
   DVEC.voxelManager.defaults.panel.simple("dve_dreamgrass", ["#dve_flora", "dreamgrass"]),
   DVEC.voxelManager.defaults.panel.simple("dve_dreamvine", ["#dve_flora", "dream-vine"]),
   DVEC.voxelManager.defaults.box.pillar("dve_dreadstonepillar", {
   top: ["#dve_solid", "dreadstone-pillar", "top"],
   bottom: ["#dve_solid", "dreadstone-pillar", "top"],
   sideBottom: ["#dve_solid", "dreadstone-pillar", "side-bottom"],
   sideMiddle: ["#dve_solid", "dreadstone-pillar"],
   sideTop: ["#dve_solid", "dreadstone-pillar", "side-top"],
   sideFloat: ["#dve_solid", "dreadstone-pillar", "top"],
  }),
   DVEC.voxelManager.defaults.liquid.simple("dve_liquiddreadether", [
   ["#dve_liquid", "liquid-dread-ether","still-1"],
   ["#dve_liquid", "liquid-dread-ether","still-1"],
  ])
]
);

```