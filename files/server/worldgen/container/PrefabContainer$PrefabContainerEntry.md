# server/worldgen/container/PrefabContainer$PrefabContainerEntry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/container/PrefabContainer$PrefabContainerEntry.java`

## Types

### class `PrefabContainerEntry`

```java
public class PrefabContainerEntry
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

