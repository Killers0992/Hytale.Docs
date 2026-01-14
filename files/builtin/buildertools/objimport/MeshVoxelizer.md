# builtin/buildertools/objimport/MeshVoxelizer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/objimport/MeshVoxelizer.java`

## Types

### class `MeshVoxelizer`

```java
final class MeshVoxelizer
```

### class `VoxelResult`

```java
final class VoxelResult extends Record
```

#### Fields

- `int bestId`
- `int[][][] blockIds`  
  _final_
- `int count`
- `return count`
- `int dx`
- `int dx`
- `int dy`
- `int dy`
- `int dz`
- `int dz`
- `int eIdx`
- `int ex`
- `int ey`
- `int ez`
- `return false`
- `return false`
- `int i`
- `int i`
- `int idx`
- `int idx`
- `int maxX`
- `int minX`
- `int nx`
- `int ny`
- `int nz`
- `boolean[][][] out`
- `int[][][] outBlockIds`
- `int outX`
- `< outX`
- `int outY`
- `< outY`
- `int outZ`
- `int plane`
- `int qh`
- `int qt`
- `int[] queue`
- `int radius`
- `int sizeX`  
  _final_
- `< sizeX`
- `< sizeX`
- `< sizeX`
- `int sizeY`  
  _final_
- `< sizeY`
- `< sizeY`
- `< sizeY`
- `int sizeZ`  
  _final_
- `< sizeZ`
- `< sizeZ`
- `< sizeZ`
- `boolean[][][] solid`
- `return solid`
- `int total`
- `return true`
- `boolean[] visited`
- `boolean[][][] voxels`  
  _final_
- `int x`
- `int x`
- `int x`
- `int x`
- `int x`
- `int y`
- `int y`
- `int y`
- `int y`
- `int y`
- `int y`
- `int y`
- `int z`
- `int z`
- `int z`
- `int z`
- `int z`
- `int z`

#### Methods / Constructors

- **ctor** `arraycopy(voxels[minX + i][minY + y], minZ, out[i][y], 0, outZ)`
- **ctor** `arraycopy(blockIds[minX + i][minY + y], minZ, outBlockIds[i][y], 0, outZ)`
- **method** `int[][][] blockIds()`  
  _public_
- **method** `int countSolid()`  
  _public_
- **method** `VoxelResult cropToSolidBounds(boolean[][][] voxels, @Nullable int[][][] blockIds, int sizeX, int sizeY, int sizeZ)`  
  _static_
- **method** `boolean equals(Object o)`  
  _final_
- **method** `void fillInteriorBlockIds(boolean[][][] solid, boolean[][][] shell, int[][][] blockIds, int defaultBlockId, int sizeX, int sizeY, int sizeZ)`  
  _static_
- **ctor** `findNearestSurfaceBlockId(blockIds, shell, x, y, z, sizeX, sizeY, sizeZ)`
- **method** `int findNearestSurfaceBlockId(int[][][] blockIds, boolean[][][] shell, int cx, int cy, int cz, int sizeX, int sizeY, int sizeZ)`  
  _static_
- **method** `boolean[][][] floodFillSolid(boolean[][][] shell, int sizeX, int sizeY, int sizeZ)`  
  _static_
- **ctor** `for(int x = 0; x < this.sizeX; x++)`
- **ctor** `for(int y = 0; y < this.sizeY; y++)`
- **ctor** `for(int z = 0; z < this.sizeZ; z++)`
- **ctor** `for(int x = 0; x < sizeX; x++)`
- **ctor** `for(int y = 0; y < sizeY; y++)`
- **ctor** `for(int z = 0; z < sizeZ; z++)`
- **ctor** `for(int x = 0; x < sizeX; x++)`
- **ctor** `for(int y = 0; y < sizeY; y++)`
- **ctor** `for(int z = 0; z < sizeZ; z++)`
- **ctor** `for(int i = 0; i < outX; i++)`
- **ctor** `for(int y = 0; y < outY; y++)`
- **ctor** `for(int x = 0; x < sizeX; x++)`
- **ctor** `for(int y = 0; y < sizeY; y++)`
- **ctor** `for(int z = 0; z < sizeZ; z++)`
- **ctor** `for(int radius = 1; radius <= 5; radius++)`
- **ctor** `for(int dx = -radius; dx <= radius; dx++)`
- **ctor** `for(int dy = -radius; dy <= radius; dy++)`
- **ctor** `for(int dz = -radius; dz <= radius; dz++)`
- **method** `int getBlockId(int x, int y, int z)`  
  _public_
- **method** `int hashCode()`  
  _final_
- **ctor** `if(voxels[x][y][z])`
- **ctor** `if(maxX < minX || maxY < minY || maxZ < minZ)`
- **ctor** `if(outBlockIds != null && blockIds != null)`
- **ctor** `if(solid[x][y][z] && !shell[x][y][z] && blockIds[x][y][z] == 0)`
- **ctor** `if(nx >= 0 && nx < sizeX && ny >= 0 && ny < sizeY && nz >= 0 && nz < sizeZ && /* 707 */ shell[nx][ny][nz] && blockIds[nx][ny][nz] != 0)`
- **method** `int sizeX()`  
  _public_
- **method** `int sizeY()`  
  _public_
- **method** `int sizeZ()`  
  _public_
- **method** `String toString()`  
  _final_
- **method** `boolean tryEnqueue(boolean[][][] shell, int sizeX, int sizeY, int sizeZ, boolean[] visited, int[] queue, int ex, int ey, int ez, int dx, int plane, int writeIndex)`  
  _static_
- **method** `public VoxelResult(boolean[][][] voxels, @Nullable int[][][] blockIds, int sizeX, int sizeY, int sizeZ)`
- **method** `new VoxelResult(new boolean[1][1][1], null, 1, 1, 1)`
- **method** `new VoxelResult(out, outBlockIds, outX, outY, outZ)`
- **method** `boolean[][][] voxels()`  
  _public_
- **ctor** `while(qh < qt)`

