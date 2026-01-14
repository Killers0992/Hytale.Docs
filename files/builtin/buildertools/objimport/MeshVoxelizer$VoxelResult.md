# builtin/buildertools/objimport/MeshVoxelizer$VoxelResult.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/objimport/MeshVoxelizer$VoxelResult.java`

## Types

### class `VoxelResult`

```java
final class VoxelResult extends Record /* */
```

#### Fields

- `int[][][] blockIds`  
  _final_
- `int count`
- `return count`
- `int sizeX`  
  _final_
- `int sizeY`  
  _final_
- `int sizeZ`  
  _final_
- `boolean[][][] voxels`  
  _final_
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **method** `int[][][] blockIds()`  
  _public_
- **method** `int countSolid()`  
  _public_
- **method** `boolean equals(Object o)`  
  _final_
- **ctor** `for(int x = 0; x < this.sizeX; x++)`
- **ctor** `for(int y = 0; y < this.sizeY; y++)`
- **ctor** `for(int z = 0; z < this.sizeZ; z++)`
- **method** `int getBlockId(int x, int y, int z)`  
  _public_
- **method** `int hashCode()`  
  _final_
- **method** `int sizeX()`  
  _public_
- **method** `int sizeY()`  
  _public_
- **method** `int sizeZ()`  
  _public_
- **method** `String toString()`  
  _final_
- **method** `public VoxelResult(boolean[][][] voxels, @Nullable int[][][] blockIds, int sizeX, int sizeY, int sizeZ)`
- **method** `boolean[][][] voxels()`  
  _public_

