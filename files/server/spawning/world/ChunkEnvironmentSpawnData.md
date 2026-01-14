# server/spawning/world/ChunkEnvironmentSpawnData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/world/ChunkEnvironmentSpawnData.java`

## Types

### class `ChunkEnvironmentSpawnData`

```java
public class ChunkEnvironmentSpawnData
```

#### Fields

- `double expectedNPCs`  
  _private_
- `double missingNPCs`
- `IntSet possibleRoleTypes`  
  _private_
- `boolean processedAsUnspawnable`  
  _private_
- `RandomChunkColumnIterator randomChunkColumnIterator`  
  _private_
- `int segmentCount`  
  _private_
- `IntSet unspawnableRoles`  
  _final_

#### Methods / Constructors

- **ctor** `add(roleIndex)`
- **method** `boolean allRolesUnspawnable()`  
  _public_
- **ctor** `contains(roleIndex)`
- **method** `double getExpectedNPCs()`  
  _public_
- **method** `RandomChunkColumnIterator getRandomChunkColumnIterator()`  
  _public_
- **ctor** `getRolesForEnvironment(environmentIndex)`
- **method** `int getSegmentCount()`  
  _public_
- **method** `double getWeight(double spawnedNPCs)`  
  _public_
- **method** `void init(int environmentIndex, @Nonnull WorldChunk chunk)`  
  _public_
- **method** `new IntOpenHashSet()`
- **method** `boolean isFullyPopulated(double spawnedNPCs)`  
  _public_
- **method** `boolean isRoleSpawnable(int roleIndex)`  
  _public_
- **method** `void markProcessedAsUnspawnable()`  
  _public_
- **method** `void markRoleAsUnspawnable(int roleIndex)`  
  _public_
- **ctor** `maxValue(0.0D, missingNPCs)`
- **method** `void registerSegment(int x, int z)`  
  _public_
- **ctor** `return(this.expectedNPCs <= spawnedNPCs)`
- **ctor** `set(x, z)`
- **method** `void updateDensity(double density)`  
  _public_
- **method** `boolean wasProcessedAsUnspawnable()`  
  _public_

