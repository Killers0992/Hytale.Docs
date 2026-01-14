# builtin/hytalegenerator/positionproviders/cached/CachedPositionProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/positionproviders/cached/CachedPositionProvider.java`

## Types

### class `CachedPositionProvider`

```java
public class CachedPositionProvider extends PositionProvider /* */
```

#### Fields

- `Vector3i address`
- `return address`
- `CacheThreadMemory cachedData`
- `PositionProvider.Context childContext`
- `ArrayList<Vector3d> generatedPositions`
- `long key`
- `Vector3i maxSection`
- `Vector3d min`
- `return min`
- `Vector3i minSection`
- `int positionAddress`
- `return positionAddress`
- `PositionProvider positionProvider`  
  _final_
- `long removedKey`
- `Vector3d[] section`
- `Vector3i sectionAddress`
- `Vector3d sectionMax`
- `Vector3d sectionMin`
- `int sectionSize`  
  _final_
- `WorkerIndexer.Data<CacheThreadMemory> threadData`  
  _private_

#### Methods / Constructors

- **ctor** `add(this.sectionSize, this.sectionSize, this.sectionSize)`
- **method** `public CachedPositionProvider(@Nonnull PositionProvider positionProvider, int sectionSize, int cacheSize, boolean useInternalThreadData, int threadCount)`
- **ctor** `clone()`
- **ctor** `Context(sectionMin, sectionMax, generatedPositions::add, null, context.workerId)`
- **ctor** `for(sectionAddress.x = minSection.x; sectionAddress.x <= maxSection.x; sectionAddress.x++)`
- **ctor** `for(sectionAddress.z = minSection.z; sectionAddress.z <= maxSection.z; sectionAddress.z++)`
- **ctor** `for(sectionAddress.y = minSection.y; sectionAddress.y <= maxSection.y; sectionAddress.y++)`
- **ctor** `for(Vector3d position : section)`
- **ctor** `get(context)`
- **method** `void get(@Nonnull PositionProvider.Context context)`  
  _public_
- **ctor** `get(context.workerId)`
- **ctor** `hash(sectionAddress.x, sectionAddress.y, sectionAddress.z)`
- **ctor** `if(sectionSize <= 0 || cacheSize < 0 || threadCount <= 0)`
- **ctor** `if(section == null)`
- **ctor** `if(voxelAddress < 0)`
- **method** `new IllegalArgumentException()`
- **ctor** `longValue()`
- **method** `void positionsIn(@Nonnull PositionProvider.Context context)`  
  _public_
- **ctor** `positionsIn(childContext)`
- **ctor** `requireNonNull(generatedPositions)`
- **ctor** `sectionAddress(context.minInclusive)`
- **ctor** `sectionAddress(context.maxExclusive)`
- **method** `Vector3i sectionAddress(@Nonnull Vector3d pointer)`  
  _private_
- **ctor** `sectionFloor(positionAddress)`
- **method** `int sectionFloor(int voxelAddress)`  
  _public_
- **ctor** `sectionMin(sectionAddress)`
- **method** `Vector3d sectionMin(@Nonnull Vector3i sectionAddress)`  
  _private_
- **ctor** `toArray(section)`
- **method** `int toSectionAddress(double position)`  
  _private_
- **ctor** `toVector3d()`
- **ctor** `toVector3i()`

