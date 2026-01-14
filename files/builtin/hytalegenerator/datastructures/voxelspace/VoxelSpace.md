# builtin/hytalegenerator/datastructures/voxelspace/VoxelSpace.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/datastructures/voxelspace/VoxelSpace.java`

## Types

### interface `VoxelSpace`

```java
public interface VoxelSpace
```

#### Methods / Constructors

- **method** `void forEach(VoxelConsumer<? super T> paramVoxelConsumer)`
- **method** `Bounds3i getBounds()`  
  _default_
- **method** `T getContent(int paramInt1, int paramInt2, int paramInt3)`
- **method** `T getContent(@Nonnull Vector3i paramVector3i)`
- **method** `String getName()`
- **method** `int getOriginX()`
- **method** `int getOriginY()`
- **method** `int getOriginZ()`
- **method** `boolean isInsideSpace(int paramInt1, int paramInt2, int paramInt3)`
- **method** `boolean isInsideSpace(@Nonnull Vector3i paramVector3i)`
- **method** `int maxX()`
- **method** `int maxY()`
- **method** `int maxZ()`
- **method** `int minX()`
- **method** `int minY()`
- **method** `int minZ()`
- **method** `void pasteFrom(@Nonnull VoxelSpace<T> paramVoxelSpace)`
- **method** `boolean replace(T paramT, int paramInt1, int paramInt2, int paramInt3, @Nonnull Predicate<T> paramPredicate)`
- **method** `boolean set(T paramT, int paramInt1, int paramInt2, int paramInt3)`
- **method** `boolean set(T paramT, @Nonnull Vector3i paramVector3i)`
- **method** `void set(T paramT)`
- **method** `void setOrigin(int paramInt1, int paramInt2, int paramInt3)`
- **method** `int sizeX()`
- **method** `int sizeY()`
- **method** `int sizeZ()`

