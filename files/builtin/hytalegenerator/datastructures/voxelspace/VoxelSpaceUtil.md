# builtin/hytalegenerator/datastructures/voxelspace/VoxelSpaceUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/datastructures/voxelspace/VoxelSpaceUtil.java`

## Types

### class `VoxelSpaceUtil`

```java
public class VoxelSpaceUtil
```

#### Fields

- `int b`
- `int bSize`
- `< concurrency`
- `VoxelSpace<T> destination`  
  _final_
- `int finalB`
- `int i`
- `int maxX`  
  _final_
- `int maxY`  
  _final_
- `int maxZ`  
  _final_
- `int minX`
- `int minX`  
  _final_
- `int minY`
- `int minY`  
  _final_
- `int minZ`
- `int minZ`  
  _final_
- `String msg`
- `String msg`
- `return null`
- `return r`
- `int sizeX`
- `int sizeY`
- `int sizeZ`
- `VoxelSpace<T> source`  
  _final_
- `LinkedList<CompletableFuture<Void>> tasks`
- `int x`
- `int x`
- `int y`
- `int y`
- `int z`
- `int z`

#### Methods / Constructors

- **method** `private BatchTransfer(VoxelSpace<T> source, VoxelSpace<T> destination, int minX, int minY, int minZ, int maxX, int maxY, int maxZ)`
- **ctor** `catch(InterruptedException|java.util.concurrent.ExecutionException e)`
- **ctor** `catch(Exception e)`
- **ctor** `for(int b = 0; b < concurrency; b++)`
- **ctor** `for(; !tasks.isEmpty()`
- **ctor** `for(int x = this.minX; x < this.maxX; x++)`
- **ctor** `if(concurrency < 1)`
- **ctor** `if(e == null)`
- **method** `new IllegalArgumentException("negative concurrency")`
- **ctor** `interrupt()`
- **ctor** `minX()`
- **ctor** `minY()`
- **ctor** `minZ()`
- **method** `void parallelCopy(@Nonnull VoxelSpace<V> source, @Nonnull VoxelSpace<V> destination, int concurrency)`
- **method** `void run()`  
  _public_
- **ctor** `severe(msg)`
- **ctor** `severe(msg)`
- **ctor** `sizeX()`
- **ctor** `sizeY()`
- **ctor** `sizeZ()`

### class `BatchTransfer`

```java
static class BatchTransfer implements Runnable /* */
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

