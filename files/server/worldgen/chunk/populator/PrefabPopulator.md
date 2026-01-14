# server/worldgen/chunk/populator/PrefabPopulator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/chunk/populator/PrefabPopulator.java`

## Types

### class `PrefabPopulator`

```java
public class PrefabPopulator
```

### class `Candidate`

```java
final class Candidate extends Record
```

#### Fields

- `IPrefabBuffer buffer`  
  _final_
- `PrefabContainer.PrefabContainerEntry entry`  
  _final_
- `PrefabPatternGenerator generator`  
  _final_
- `int priority`  
  _final_
- `PrefabRotation rotation`  
  _final_
- `WorldGenPrefabSupplier supplier`  
  _final_
- `int x`  
  _final_
- `int y`  
  _final_
- `int z`  
  _final_

#### Methods / Constructors

- **method** `IPrefabBuffer buffer()`  
  _public_
- **method** `private Candidate(int x, int y, int z, int priority, PrefabRotation rotation, IPrefabBuffer buffer, WorldGenPrefabSupplier supplier, PrefabContainer.PrefabContainerEntry entry, PrefabPatternGenerator generator)`
- **method** `PrefabContainer.PrefabContainerEntry entry()`  
  _public_
- **method** `boolean equals(Object o)`  
  _final_
- **method** `PrefabPatternGenerator generator()`  
  _public_
- **method** `int hashCode()`  
  _final_
- **method** `int priority()`  
  _public_
- **method** `PrefabRotation rotation()`  
  _public_
- **method** `WorldGenPrefabSupplier supplier()`  
  _public_
- **method** `String toString()`  
  _final_
- **method** `int x()`  
  _public_
- **method** `int y()`  
  _public_
- **method** `int z()`  
  _public_

