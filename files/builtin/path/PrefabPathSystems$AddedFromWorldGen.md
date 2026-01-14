# builtin/path/PrefabPathSystems$AddedFromWorldGen.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/path/PrefabPathSystems$AddedFromWorldGen.java`

## Types

### class `AddedFromWorldGen`

```java
public class AddedFromWorldGen extends HolderSystem<EntityStore> /* */
```

#### Fields

- `Set<Dependency<EntityStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `FromWorldGen> FROM_WORLD_GEN_COMPONENT_TYPE`
- `PatrolPathMarkerEntity> PATH_MARKER_ENTITY_COMPONENT_TYPE`
- `Query<EntityStore> QUERY`  
  _final_
- `return QUERY`
- `WorldGenId> WORLD_GEN_ID_COMPONENT_TYPE`

#### Methods / Constructors

- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getPreClearMarkersGroup()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_

