# builtin/hytalegenerator/datastructures/voxelspace/ArrayVoxelSpace.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/datastructures/voxelspace/ArrayVoxelSpace.java`

## Types

### class `ArrayVoxelSpace`

```java
public class ArrayVoxelSpace implements VoxelSpace<T>
```

#### Fields

- `ArrayVoxelSpace<T> clone`
- `return clone`
- `T[] contents`  
  _final_
- `return false`
- `return false`
- `T[] fastReset`  
  _protected_
- `int i`
- `String name`  
  _protected_
- `VoxelCoordinate origin`  
  _protected_
- `int sizeX`  
  _final_
- `int sizeY`  
  _final_
- `int sizeZ`  
  _final_
- `return true`
- `return true`
- `int x`
- `int x`
- `int x`
- `int y`
- `int y`
- `int y`
- `int z`
- `int z`
- `int z`

#### Methods / Constructors

- **ctor** `arraycopy(this.fastReset, 0, this.contents, 0, this.fastReset.length)`
- **method** `int arrayIndex(int x, int y, int z)`  
  _private_
- **method** `public ArrayVoxelSpace(@Nonnull Bounds3i bounds)`
- **method** `public ArrayVoxelSpace(@Nonnull String name, int sizeX, int sizeY, int sizeZ, int originX, int originY, int originZ)`
- **method** `public ArrayVoxelSpace(int sizeX, int sizeY, int sizeZ)`
- **method** `public ArrayVoxelSpace(@Nonnull VoxelSpace<T> voxelSpace)`
- **method** `new ArrayVoxelSpace(this.name, this.sizeX, this.sizeY, this.sizeZ, this.origin.x, this.origin.y, this.origin.z)`
- **ctor** `clone()`
- **ctor** `clone()`
- **method** `ArrayVoxelSpace<T> clone()`  
  _public_
- **method** `void disableFastReset()`  
  _public_
- **method** `void fastReset()`  
  _public_
- **ctor** `for(int i = 0; i < this.fastReset.length;)`
- **ctor** `for(int x = source.minX()`
- **ctor** `for(int y = source.minY()`
- **ctor** `for(int z = source.minZ()`
- **ctor** `for(int x = minX()`
- **ctor** `for(int y = minY()`
- **ctor** `for(int z = minZ()`
- **ctor** `for(int x = minX()`
- **ctor** `for(int y = minY()`
- **ctor** `for(int z = minZ()`
- **method** `void forEach(@Nonnull VoxelConsumer<? super T> action)`  
  _public_
- **method** `T getContent(int x, int y, int z)`  
  _public_
- **method** `T getContent(@Nonnull Vector3i position)`  
  _public_
- **method** `return getContent(position.x, position.y, position.z)`
- **ctor** `getName()`
- **method** `String getName()`  
  _public_
- **method** `VoxelCoordinate getOrigin()`
- **method** `int getOriginX()`  
  _public_
- **method** `int getOriginY()`  
  _public_
- **method** `int getOriginZ()`  
  _public_
- **method** `boolean hasFastReset()`  
  _public_
- **ctor** `if(sizeX < 1 || sizeY < 1 || sizeZ < 1)`
- **ctor** `if(sizeX < 1 || sizeY < 1 || sizeZ < 1)`
- **method** `new IllegalArgumentException("invalid size " + sizeX + " " + sizeY + " " + sizeZ)`
- **method** `new IllegalArgumentException("invalid size " + sizeX + " " + sizeY + " " + sizeZ)`
- **method** `new IllegalArgumentException("outside schematic")`
- **method** `new IllegalStateException("no fast-reset")`
- **method** `boolean isInsideSpace(int x, int y, int z)`  
  _public_
- **method** `boolean isInsideSpace(@Nonnull Vector3i position)`  
  _public_
- **method** `return isInsideSpace(position.x, position.y, position.z)`
- **ctor** `maxX()`
- **method** `< maxX()`
- **method** `< maxX()`
- **method** `int maxX()`  
  _public_
- **ctor** `maxY()`
- **method** `< maxY()`
- **method** `< maxY()`
- **method** `int maxY()`  
  _public_
- **ctor** `maxZ()`
- **method** `< maxZ()`
- **method** `< maxZ()`
- **method** `int maxZ()`  
  _public_
- **method** `int minX()`  
  _public_
- **method** `int minY()`  
  _public_
- **method** `int minZ()`  
  _public_
- **method** `new NullPointerException()`
- **method** `new NullPointerException()`
- **method** `new NullPointerException()`
- **method** `void pasteFrom(@Nonnull VoxelSpace<T> source)`  
  _public_
- **method** `boolean replace(T replacement, int x, int y, int z, @Nonnull Predicate<T> mask)`  
  _public_
- **ctor** `return(this.fastReset != null)`
- **ctor** `return(x + this.origin.x >= 0 && x + this.origin.x < this.sizeX && y + this.origin.y >= 0 && y + this.origin.y < this.sizeY && z + this.origin.z >= 0 && z + this.origin.z < this.sizeZ)`
- **method** `boolean set(T content, int x, int y, int z)`  
  _public_
- **method** `boolean set(T content, @Nonnull Vector3i position)`  
  _public_
- **method** `return set(content, position.x, position.y, position.z)`
- **method** `void set(T content)`  
  _public_
- **ctor** `set(content, x, y, z)`
- **ctor** `set(replacement, x, y, z)`
- **method** `void setFastResetTo(T e)`  
  _public_
- **method** `void setOrigin(int x, int y, int z)`  
  _public_
- **method** `int sizeX()`  
  _public_
- **method** `int sizeY()`  
  _public_
- **method** `int sizeZ()`  
  _public_
- **method** `T[] toArray()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `new VoxelCoordinate(originX, originY, originZ)`
- **method** `new VoxelCoordinate(0, 0, 0)`

