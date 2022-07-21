   N
W -|- E 
   S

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
            P  /  |
    1V2 2V1  /    |
           / \    |
        /  |      |
L1    /    |   \  |
1V1 /  \   |      |      
   |    \  |      |
   |     \ |     \|         
   |--------------|
1V4     1V3 2V4  2V3


````

```math
$\sqrt{3x-1}+(1+x)^2$
```



