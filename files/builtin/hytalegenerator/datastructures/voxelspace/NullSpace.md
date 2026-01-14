# builtin/hytalegenerator/datastructures/voxelspace/NullSpace.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/datastructures/voxelspace/NullSpace.java`

## Types

### class `NullSpace`

```java
public class NullSpace implements VoxelSpace<V>
```

#### Fields

- `return false`
- `return false`
- `return false`
- `NullSpace INSTANCE`  
  _final_
- `return INSTANCE`
- `return INSTANCE`
- `return null`

#### Methods / Constructors

- **method** `void forEach(VoxelConsumer<? super V> action)`  
  _public_
- **method** `V getContent(int x, int y, int z)`  
  _public_
- **method** `V getContent(@Nonnull Vector3i position)`  
  _public_
- **method** `return getContent(position.x, position.y, position.z)`
- **method** `String getName()`  
  _public_
- **method** `int getOriginX()`  
  _public_
- **method** `int getOriginY()`  
  _public_
- **method** `int getOriginZ()`  
  _public_
- **method** `NullSpace<V> instance()`
- **method** `NullSpace<V> instance(@Nonnull Class<V> clazz)`
- **method** `boolean isInsideSpace(int x, int y, int z)`  
  _public_
- **method** `boolean isInsideSpace(@Nonnull Vector3i position)`  
  _public_
- **method** `return isInsideSpace(position.x, position.y, position.z)`
- **method** `int maxX()`  
  _public_
- **method** `int maxY()`  
  _public_
- **method** `int maxZ()`  
  _public_
- **method** `int minX()`  
  _public_
- **method** `int minY()`  
  _public_
- **method** `int minZ()`  
  _public_
- **method** `new NullSpace()`
- **method** `void pasteFrom(@Nonnull VoxelSpace<V> source)`  
  _public_
- **method** `boolean replace(V replacement, int x, int y, int z, @Nonnull Predicate<V> mask)`  
  _public_
- **method** `boolean set(V content, int x, int y, int z)`  
  _public_
- **method** `boolean set(V content, @Nonnull Vector3i position)`  
  _public_
- **method** `return set(content, position.x, position.y, position.z)`
- **method** `void set(V content)`  
  _public_
- **method** `void setOrigin(int x, int y, int z)`  
  _public_
- **method** `int sizeX()`  
  _public_
- **method** `int sizeY()`  
  _public_
- **method** `int sizeZ()`  
  _public_

