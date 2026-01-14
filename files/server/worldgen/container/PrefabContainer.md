# server/worldgen/container/PrefabContainer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/container/PrefabContainer.java`

## Types

### class `PrefabContainer`

```java
public class PrefabContainer
```

#### Fields

- `IChunkBounds bounds`
- `PrefabContainerEntry[] entries`  
  _final_
- `int environmentId`  
  _final_
- `int extend`  
  _protected_
- `int lengthX`
- `int lengthZ`
- `int max`
- `return max`
- `int max`
- `int maxSize`  
  _final_
- `PrefabPatternGenerator prefabPatternGenerator`  
  _final_
- `IWeightedMap<WorldGenPrefabSupplier> prefabs`  
  _final_

#### Methods / Constructors

- **ctor** `for(PrefabContainerEntry entry : entries)`
- **method** `PrefabContainerEntry[] getEntries()`  
  _public_
- **method** `int getEnvironmentId()`  
  _public_
- **method** `int getExtents()`  
  _public_
- **ctor** `getLowBoundX()`
- **ctor** `getLowBoundZ()`
- **ctor** `getMaxSize(entries)`
- **method** `int getMaxSize()`  
  _public_
- **method** `int getMaxSize(PrefabContainerEntry[] entries)`  
  _static_
- **method** `PrefabPatternGenerator getPrefabPatternGenerator()`  
  _public_
- **method** `IWeightedMap<WorldGenPrefabSupplier> getPrefabs()`  
  _public_
- **ctor** `if(this.extend == -1)`
- **ctor** `maxValue(max, lengthX, lengthZ)`
- **method** `public PrefabContainer(PrefabContainerEntry[] entries)`
- **method** `public PrefabContainerEntry(IWeightedMap<WorldGenPrefabSupplier> prefabs, PrefabPatternGenerator prefabPatternGenerator, int environmentId)`
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_

### class `PrefabContainerEntry`

```java
static class PrefabContainerEntry
```

#### Fields

- `IChunkBounds bounds`
- `int environmentId`  
  _final_
- `int extend`  
  _protected_
- `int lengthX`
- `int lengthZ`
- `int max`
- `PrefabPatternGenerator prefabPatternGenerator`  
  _final_
- `IWeightedMap<WorldGenPrefabSupplier> prefabs`  
  _final_

#### Methods / Constructors

- **method** `int getEnvironmentId()`  
  _public_
- **method** `int getExtents()`  
  _public_
- **ctor** `getLowBoundX()`
- **ctor** `getLowBoundZ()`
- **method** `PrefabPatternGenerator getPrefabPatternGenerator()`  
  _public_
- **method** `IWeightedMap<WorldGenPrefabSupplier> getPrefabs()`  
  _public_
- **ctor** `if(this.extend == -1)`
- **ctor** `maxValue(max, lengthX, lengthZ)`
- **method** `public PrefabContainerEntry(IWeightedMap<WorldGenPrefabSupplier> prefabs, PrefabPatternGenerator prefabPatternGenerator, int environmentId)`
- **method** `String toString()`  
  _public_

