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


### Multi - Level Side Face
```console      
                  V2
                / |
              /   |
            /     |
          / \     |
        /    \    |
      /       \   |
 V1 /          \  |      
   |            \ |
   |             \|         
   |--------------|
 V4                V3

````
