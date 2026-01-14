# server/worldgen/cave/CaveGenerator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cave/CaveGenerator.java`

## Types

### class `CaveGenerator`

```java
public class CaveGenerator
```

#### Fields

- `Vector3d anchor`
- `Int2FlagsCondition biomeMask`
- `Int2FlagsCondition biomeMask`
- `int biomeMaskResult`
- `ZoneBiomeResult biomeResult`
- `ZoneBiomeResult biomeResult`
- `Cave cave`
- `return cave`
- `CaveType caveType`
- `CaveType[] caveTypes`  
  _final_
- `CaveNodeType.CaveNodeChildEntry[] childEntries`
- `CaveNodeType.CaveNodeChildEntry[] childEntries`
- `return childEntries`
- `int childrenCount`
- `CavePrefabContainer.CavePrefabEntry.CavePrefabConfig config`
- `CavePrefabContainer container`
- `IDoubleRange countArray`
- `int depth`
- `int endBiomeMaskResult`
- `CavePrefab entity`
- `return false`
- `return false`
- `FastRandom fastRandom`
- `int generatedChildren`
- `int hash`
- `int i`
- `int iterations`
- `< iterations`
- `int j`
- `int limit`
- `return limit`
- `int nextDepth`
- `int nextDepth`
- `return nextDepth`
- `CaveNode node`
- `CaveNode node`
- `return null`
- `Vector3d origin`
- `Vector3d origin`
- `PrefabRotation parentRotation`
- `float pitch`
- `float pitch`
- `WorldGenPrefabSupplier prefab`
- `Random random`
- `CaveNodeType.CaveNodeChildEntry[] randomized`
- `return randomized`
- `int repeat`
- `< repeat`
- `PrefabRotation rotation`
- `int seedOffset`
- `int seedOffset`
- `CaveNodeShape shape`
- `CaveNodeShape shape`
- `CaveNodeShape shape`
- `int startBiomeMaskResult`
- `return true`
- `return true`
- `CaveNodeType type`
- `CaveNodeType type`
- `Vector3d vector`
- `return vector`
- `int x`
- `int x`
- `int x`
- `int y`
- `int y`
- `float yaw`
- `float yaw`
- `float yaw`
- `int z`
- `int z`
- `int z`

#### Methods / Constructors

- **ctor** `add(0.5D, 0.5D, 0.5D)`
- **ctor** `addNode(node)`
- **ctor** `addNode(node)`
- **ctor** `addPrefab(entity)`
- **ctor** `arraycopy(childEntries, 0, randomized, 0, randomized.length)`
- **ctor** `assign(anchor)`
- **ctor** `calc(yaw, random)`
- **method** `new Cave(caveType)`
- **method** `public CaveGenerator(CaveType[] caveTypes)`
- **method** `new CaveNode(seed + seedOffset, type, shape, yaw, pitch)`
- **method** `new CaveNode(hash, type, shape, yaw, pitch)`
- **ctor** `compile()`
- **ctor** `continueNode(seed, chunkGenerator, cave, node, depth, random)`
- **method** `void continueNode(int seed, @Nonnull ChunkGenerator chunkGenerator, @Nonnull Cave cave, @Nonnull CaveNode parent, int depth, @Nonnull Random random)`  
  _protected_
- **ctor** `continueNode(seed, chunkGenerator, cave, node, nextDepth, random)`
- **ctor** `eval(seed, x, y, z)`
- **method** `new FastRandom(seedOffset)`
- **ctor** `floor(vec.x)`
- **ctor** `floor(vec.y)`
- **ctor** `floor(vec.z)`
- **ctor** `for(CaveNodeType.CaveNodeChildEntry childEntry : childEntries)`
- **ctor** `for(int j = 0; j < repeat; j++)`
- **ctor** `for(int i = 0; i < iterations; i++)`
- **method** `Cave generate(int seed, @Nonnull ChunkGenerator chunkGenerator, @Nonnull CaveType caveType, int x, int y, int z)`  
  _public_
- **ctor** `generateCaveNodeShape(random, caveType, null, null, origin, yaw, pitch)`
- **ctor** `generatePrefab(seed, chunkGenerator, parent, node, entry, random)`
- **method** `void generatePrefab(int seed, @Nonnull ChunkGenerator chunkGenerator, @Nullable CaveNode parent, @Nonnull CaveNode caveNode, @Nonnull CavePrefabContainer.CavePrefabEntry entry, @Nonnull Random random)`  
  _protected_
- **ctor** `generatePrefabs(seed, chunkGenerator, parent, node)`
- **method** `void generatePrefabs(int seed, @Nonnull ChunkGenerator chunkGenerator, CaveNode parent, @Nonnull CaveNode node)`  
  _protected_
- **ctor** `get(random)`
- **ctor** `getAnchor()`
- **ctor** `getAnchor(vector, vector.x, vector.y, vector.z)`
- **ctor** `getBiomeMask()`
- **ctor** `getBiomeMask()`
- **ctor** `getBiomeMaskResult(seed, chunkGenerator, biomeMask, origin)`
- **method** `int getBiomeMaskResult(int seed, @Nonnull ChunkGenerator chunkGenerator, @Nonnull Int2FlagsCondition mask, @Nonnull Vector3d vec)`  
  _protected_
- **ctor** `getCaveType()`
- **method** `CaveType[] getCaveTypes()`  
  _public_
- **method** `CaveNodeType.CaveNodeChildEntry[] getChildEntriesRandomized(@Nonnull CaveNodeType type, @Nonnull Random random)`  
  _protected_
- **ctor** `getChildOrigin(parent, parentRotation, childEntry)`
- **method** `Vector3d getChildOrigin(@Nonnull CaveNode parentNode, @Nullable PrefabRotation parentRotation, @Nonnull CaveNodeType.CaveNodeChildEntry childEntry)`  
  _protected_
- **ctor** `getChildren()`
- **method** `int getChildrenCount(@Nonnull CaveNodeType type, Random random)`  
  _protected_
- **ctor** `getChildrenCountBounds()`
- **ctor** `getChildYaw(parent, parentRotation, childEntry, random)`
- **method** `float getChildYaw(@Nonnull CaveNode parentNode, @Nullable PrefabRotation parentRotation, @Nonnull CaveNodeType.CaveNodeChildEntry childEntry, Random random)`  
  _protected_
- **ctor** `getConfig()`
- **ctor** `getEnd()`
- **ctor** `getEntryNode()`
- **ctor** `getHeight(seed, x, z, caveNode)`
- **ctor** `getNextDepth(childEntry, depth, random)`
- **method** `int getNextDepth(@Nonnull CaveNodeType.CaveNodeChildEntry entry, int depth, Random random)`  
  _protected_
- **ctor** `getPrefabContainer()`
- **ctor** `getPrefabRotation()`
- **ctor** `getRandom()`
- **ctor** `getRepeatCounter(childEntry, random)`
- **method** `int getRepeatCounter(@Nonnull CaveNodeType.CaveNodeChildEntry entry, Random random)`  
  _protected_
- **ctor** `getRotation(parent)`
- **method** `PrefabRotation getRotation(@Nonnull CaveNode caveNode)`  
  _protected_
- **ctor** `getRotation(random)`
- **ctor** `getShape()`
- **ctor** `getStartDepth(random)`
- **ctor** `getStartPitch(random)`
- **ctor** `getStartYaw(random)`
- **ctor** `getZoneBiomeResultAt(seed, x, z)`
- **ctor** `getZoneBiomeResultAt(seed, x, z)`
- **ctor** `if(countArray == null)`
- **ctor** `if(parentRotation != null && parentRotation != PrefabRotation.ROTATION_0)`
- **ctor** `if(limit < nextDepth)`
- **method** `boolean isMatchingBiome(int seed, @Nonnull ChunkGenerator chunkGenerator, @Nonnull IIntCondition condition, int x, int z)`  
  _protected_
- **method** `boolean isMatchingHeight(int seed, @Nonnull Vector3d vec, @Nonnull ICoordinateCondition condition)`  
  _protected_
- **ctor** `newCave(caveType)`
- **method** `Cave newCave(CaveType caveType)`  
  _protected_
- **ctor** `nextInt()`
- **ctor** `nextInt()`
- **ctor** `randomX(random)`
- **ctor** `randomZ(random)`
- **ctor** `rehash(seed, x, y, z)`
- **ctor** `rotate(vector)`
- **method** `boolean shouldGenerateChild(@Nonnull CaveNodeType.CaveNodeChildEntry entry, @Nonnull Random random)`  
  _protected_
- **method** `void startCave(int seed, @Nonnull ChunkGenerator chunkGenerator, @Nonnull Cave cave, @Nonnull Vector3d origin, @Nonnull Random random)`  
  _protected_
- **ctor** `subtract(0.5D, 0.5D, 0.5D)`
- **method** `new Vector3d(x, y, z)`

