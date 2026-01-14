# builtin/hytalegenerator/datastructures/voxelspace/VoxelSpaceUtil$BatchTransfer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/datastructures/voxelspace/VoxelSpaceUtil$BatchTransfer.java`

## Types

### class `BatchTransfer`

```java
class BatchTransfer implements Runnable /* */
```

#### Fields

- `VoxelSpace<T> destination`  
  _final_
- `int maxX`  
  _final_
- `int maxY`  
  _final_
- `int maxZ`  
  _final_
- `int minX`  
  _final_
- `int minY`  
  _final_
- `int minZ`  
  _final_
- `String msg`
- `VoxelSpace<T> source`  
  _final_
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **method** `private BatchTransfer(VoxelSpace<T> source, VoxelSpace<T> destination, int minX, int minY, int minZ, int maxX, int maxY, int maxZ)`
- **ctor** `catch(Exception e)`
- **ctor** `for(int x = this.minX; x < this.maxX; x++)`
- **method** `void run()`  
  _public_
- **ctor** `severe(msg)`

