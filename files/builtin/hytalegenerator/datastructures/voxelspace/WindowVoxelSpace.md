# builtin/hytalegenerator/datastructures/voxelspace/WindowVoxelSpace.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/datastructures/voxelspace/WindowVoxelSpace.java`

## Types

### class `WindowVoxelSpace`

```java
public class WindowVoxelSpace implements VoxelSpace<T> /* */
```

#### Fields

- `return false`
- `return false`
- `VoxelCoordinate max`  
  _final_
- `VoxelCoordinate min`  
  _final_
- `int offset`
- `int offset`
- `int offset`
- `return this`
- `VoxelSpace<T> wrappedVoxelSpace`  
  _final_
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

- **ctor** `for(int x = minX()`
- **ctor** `for(int y = minY()`
- **ctor** `for(int z = minZ()`
- **ctor** `for(int x = source.minX()`
- **ctor** `for(int y = source.minY()`
- **ctor** `for(int z = source.minZ()`
- **ctor** `for(int x = minX()`
- **ctor** `for(int y = minY()`
- **ctor** `for(int z = minZ()`
- **method** `void forEach(@Nonnull VoxelConsumer<? super T> action)`  
  _public_
- **method** `T getContent(int x, int y, int z)`  
  _public_
- **ctor** `getContent(x, y, z)`
- **method** `T getContent(@Nonnull Vector3i position)`  
  _public_
- **method** `return getContent(position.x, position.y, position.z)`
- **method** `String getName()`  
  _public_
- **ctor** `getName()`
- **method** `int getOriginX()`  
  _public_
- **method** `int getOriginY()`  
  _public_
- **method** `int getOriginZ()`  
  _public_
- **method** `VoxelSpace<T> getWrappedSchematic()`  
  _public_
- **method** `new IllegalArgumentException("invalid values")`
- **method** `new IllegalArgumentException("outside schematic")`
- **method** `new IllegalArgumentException("outside schematic")`
- **method** `boolean isInsideSpace(int x, int y, int z)`  
  _public_
- **method** `boolean isInsideSpace(@Nonnull Vector3i position)`  
  _public_
- **method** `return isInsideSpace(position.x, position.y, position.z)`
- **method** `< maxX()`
- **ctor** `maxX()`
- **method** `< maxX()`
- **method** `int maxX()`  
  _public_
- **method** `< maxY()`
- **ctor** `maxY()`
- **method** `< maxY()`
- **method** `int maxY()`  
  _public_
- **method** `< maxZ()`
- **ctor** `maxZ()`
- **method** `< maxZ()`
- **method** `int maxZ()`  
  _public_
- **ctor** `minX()`
- **method** `int minX()`  
  _public_
- **ctor** `minY()`
- **method** `int minY()`  
  _public_
- **ctor** `minZ()`
- **method** `int minZ()`  
  _public_
- **method** `void pasteFrom(@Nonnull VoxelSpace<T> source)`  
  _public_
- **method** `boolean replace(T replacement, int x, int y, int z, @Nonnull Predicate<T> mask)`  
  _public_
- **ctor** `replace(replacement, x, y, z, mask)`
- **method** `boolean set(T content, int x, int y, int z)`  
  _public_
- **ctor** `set(content, x, y, z)`
- **method** `boolean set(T content, @Nonnull Vector3i position)`  
  _public_
- **method** `return set(content, position.x, position.y, position.z)`
- **method** `void set(T content)`  
  _public_
- **ctor** `set(content, x, y, z)`
- **method** `void setOrigin(int x, int y, int z)`  
  _public_
- **method** `WindowVoxelSpace<T> setWindow(int minX, int minY, int minZ, int maxX, int maxY, int maxZ)`  
  _public_
- **method** `int sizeX()`  
  _public_
- **method** `int sizeY()`  
  _public_
- **method** `int sizeZ()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `new UnsupportedOperationException("can't set origin of window")`
- **method** `public WindowVoxelSpace(@Nonnull VoxelSpace<T> voxelSpace)`

