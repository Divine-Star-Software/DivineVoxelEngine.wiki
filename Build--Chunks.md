## Build & Rebuild Single Chunks

To build a chunk you must call either **buildChunk** or from the DivineVoxelEngineWord (`DVEW`) object. 

```ts
DVEW.buildChunk(x, y, z);
```

To remove a chunk you must call **removeChunk**:

```ts
DVEW.removeChunk(x,y,z);
```

## Build & Rebuild World Columns

To build a world column you can use `buildWorldColumn`:
```ts
DVEW.buildWorldColumn(x,z);
```

