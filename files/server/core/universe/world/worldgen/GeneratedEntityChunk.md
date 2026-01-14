# server/core/universe/world/worldgen/GeneratedEntityChunk.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/worldgen/GeneratedEntityChunk.java`

## Types

### class `GeneratedEntityChunk`

```java
public class GeneratedEntityChunk
```

### class `EntityWrapperEntry`

```java
final class EntityWrapperEntry extends Record
```

#### Fields

- `Holder<EntityStore>[] entityHolders`  
  _final_
- `Vector3i offset`  
  _final_
- `PrefabRotation rotation`  
  _final_
- `int worldgenId`  
  _final_

#### Methods / Constructors

- **method** `Holder<EntityStore>[] entityHolders()`  
  _public_
- **method** `public EntityWrapperEntry(Vector3i offset, PrefabRotation rotation, Holder<EntityStore>[] entityHolders, int worldgenId)`
- **method** `boolean equals(Object o)`  
  _final_
- **method** `int hashCode()`  
  _final_
- **method** `Vector3i offset()`  
  _public_
- **method** `PrefabRotation rotation()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `int worldgenId()`  
  _public_

