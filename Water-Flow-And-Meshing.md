```console
   N
W -|- E 
   S
```

### Top Face

```console
             N
    V2                V3
      |--------------|
      |         /    |
  W   |       /      |   E      
      |     /        |
      |   /          |         
      |--------------|
    V1                V4
             S
````

### Side Face

```console
V1                V2
  |--------------|
  |    \         |
  |      \       |      
  |        \     |
  |          \   |         
  |--------------|
V4                V3
````

### Vertex Level Mapping 


| Face  | Vertexes                    |
|-------|-----------------------------|
| East  | `V1` = `TV4` & `V2` = `TV3` |
| West  | `V1` = `TV2` & `V2` = `TV1` |
| South | `V1` = `TV1` & `V2` = `TV4` |
| North | `V1` = `TV3` & `V2` = `TV2` |


### Slip Side Face
```console
                  L2
                 2V2
           P   /  |
    1V2 2V1  /    |
           / \    |
        /  |      |
L1    /    |   \  |
1V1 /  \   |      |      
   |    \  |      |
   |     \ |     \|         
   |--------------|
1V4     1V3 2V4  2V3
F1           F2

````

```TS

//example east face 
const p = 1 - (((1 + vertexLevels.v4v) + (1 + vertexLevels.v3v)) / 2);
//make face 1 using half dimensions 
transform.v1.y = vertexLevels.v4v;
transform.v2.y = p;
const uvs1= {
  ws1 : 0,
  ws2 : 0,
  hs1 : vertexLevels.v4v,
  hs2 : p,
  we1 : 0.5,
  we2 : 0.5,
  he1 : 1,
  he2 : 1,
};
buildFace("east",uvs1);
//make face 2 using half dimensions
position.z += .5;
transform.v1.y = p;
transform.v2.y = vertexLevels.v3v;
const uvs2 = {
  ws1 : 0,
  ws2 : 0,
  hs1 : p,
  hs2 : vertexLevels.v3v,
  we1 : 0.5,
  we2 : 0.5,
  he1 : 1,
  he2 : 1,
};
buildFace("east",uvs2);
```
