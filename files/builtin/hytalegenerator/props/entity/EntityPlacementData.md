# builtin/hytalegenerator/props/entity/EntityPlacementData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/props/entity/EntityPlacementData.java`

## Types

### class `EntityPlacementData`

```java
public class EntityPlacementData implements MemInstrument
```

#### Fields

- `Holder<EntityStore> entityHolder`  
  _final_
- `int objectId`  
  _final_
- `Vector3i offset`  
  _final_
- `PrefabRotation rotation`  
  _final_
- `long size_bytes`

#### Methods / Constructors

- **method** `public EntityPlacementData(Vector3i offset, PrefabRotation rotation, Holder<EntityStore> entityHolder, int objectId)`
- **method** `Holder<EntityStore> getEntityHolder()`  
  _public_
- **method** `MemInstrument.Report getMemoryUsage()`  
  _public_
- **method** `int getObjectId()`  
  _public_
- **method** `Vector3i getOffset()`  
  _public_
- **method** `PrefabRotation getRotation()`  
  _public_
- **ctor** `Report(48L)`

