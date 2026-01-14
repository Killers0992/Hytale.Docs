# server/worldgen/chunk/ValidationUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/chunk/ValidationUtil.java`

## Types

### class `ValidationUtil`

```java
public class ValidationUtil
```

#### Fields

- `CavePrefabContainer.CavePrefabEntry[] cavePrefabEntries`
- `CaveNodeType.CaveNodeChildEntry[] children`
- `return false`
- `int i`
- `int i`
- `int i`
- `boolean invalid`
- `boolean invalid`
- `return invalid`
- `boolean invalid`
- `return invalid`
- `boolean invalid`
- `return invalid`
- `boolean invalid`
- `return invalid`
- `boolean invalid`
- `return invalid`
- `int j`
- `int n`
- `CaveNodeType[] nodes`
- `PrefabContainer.PrefabContainerEntry[] prefabContainerEntries`
- `WorldGenPrefabSupplier[] suppliers`
- `WorldGenPrefabSupplier[] suppliers`
- `Deque<String> trace`
- `return true`

#### Methods / Constructors

- **method** `boolean arePrefabsInvalid(@Nonnull IWeightedMap<WorldGenPrefabSupplier> prefabs, @Nonnull Deque<String> trace)`  
  _static_
- **ctor** `booleanValue()`
- **ctor** `catch(Throwable e)`
- **ctor** `catch(Throwable e)`
- **ctor** `for(int i = 0; i < prefabContainerEntries.length; i++)`
- **ctor** `for(int j = 0; j < cavePrefabEntries.length; j++)`
- **ctor** `for(int i = 0; i < children.length; i++)`
- **ctor** `for(int n = 0; n < nodes.length; n++)`
- **ctor** `for(int i = 0; i < suppliers.length; i++)`
- **ctor** `for(WorldGenPrefabSupplier childSupplier : suppliers)`
- **ctor** `get()`
- **ctor** `getChildren()`
- **ctor** `getEntries()`
- **ctor** `getEntries()`
- **ctor** `internalKeys()`
- **ctor** `internalKeys()`
- **method** `boolean isBiomeInvalid(@Nonnull Biome biome, @Nonnull Deque<String> trace)`  
  _static_
- **method** `boolean isCaveNodeInvalid(@Nonnull CaveNodeType caveNodeType, @Nonnull Set<String> encounteredNodes, @Nonnull Deque<String> trace)`  
  _static_
- **method** `boolean isChildPrefabInvalid(@Nonnull PrefabBuffer.ChildPrefab childMarker, @Nonnull WorldGenPrefabLoader loader, @Nonnull Deque<String> trace)`  
  _static_
- **method** `boolean isInvalid(@Nonnull ZonePatternProvider zonePatternProvider, @Nonnull Executor executor)`  
  _static_
- **method** `boolean isZoneInvalid(@Nonnull Zone zone, @Nonnull Deque<String> trace)`  
  _static_
- **ctor** `push("Prefabs[" + i + "]")`
- **ctor** `push("Prefabs[" + j + "]")`
- **ctor** `push("Children[" + i + "].Node[" + n + "]")`
- **ctor** `push("Prefabs[" + i + "]")`
- **ctor** `valueOf(invalid)`

