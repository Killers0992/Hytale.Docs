# server/spawning/spawnmarkers/SpawnMarkerSystems$AddedFromWorldGen.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/spawnmarkers/SpawnMarkerSystems$AddedFromWorldGen.java`

## Types

### class `AddedFromWorldGen`

```java
public class AddedFromWorldGen extends HolderSystem<EntityStore> /* */
```

#### Fields

- `SpawnMarkerEntity> componentType`
- `FromWorldGen> fromWorldGenComponentType`
- `Query<EntityStore> query`  
  _final_
- `WorldGenId> worldGenIdComponentType`

#### Methods / Constructors

- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getPreClearMarkersGroup()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_

