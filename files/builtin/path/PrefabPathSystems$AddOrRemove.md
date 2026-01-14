# builtin/path/PrefabPathSystems$AddOrRemove.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/path/PrefabPathSystems$AddOrRemove.java`

## Types

### class `AddOrRemove`

```java
public class AddOrRemove extends HolderSystem<EntityStore>
```

#### Fields

- `Set<Dependency<EntityStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `int lastIndex`
- `HytaleLogger LOGGER`  
  _final_
- `ModelComponent> MODEL_COMPONENT_TYPE`
- `IPrefabPath path`
- `UUID path`
- `PatrolPathMarkerEntity> PATH_MARKER_ENTITY_COMPONENT_TYPE`
- `UUID pathId`
- `PatrolPathMarkerEntity pathMarker`
- `PatrolPathMarkerEntity pathMarker`
- `String pathName`
- `WorldPathData> STORE_WORLD_PATH_DATA_RESOURCE_TYPE`
- `WorldGenId> WORLD_GEN_ID_COMPONENT_TYPE`
- `int worldgenId`
- `int worldgenId`
- `WorldGenId worldGenIdComponent`
- `WorldGenId worldGenIdComponent`
- `WorldPathData worldPathData`
- `WorldPathData worldPathData`

#### Methods / Constructors

- **ctor** `forEnclosingClass()`
- **ctor** `getComponent(PATH_MARKER_ENTITY_COMPONENT_TYPE)`
- **ctor** `getComponent(WORLD_GEN_ID_COMPONENT_TYPE)`
- **ctor** `getComponent(WORLD_GEN_ID_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getOrConstructPrefabPath(worldgenId, pathId, pathName, com.hypixel.hytale.builtin.path.path.PatrolPath::new)`
- **ctor** `getPathId()`
- **ctor** `getPathId()`
- **ctor** `getPathName()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getResource(STORE_WORLD_PATH_DATA_RESOURCE_TYPE)`
- **ctor** `getResourceType()`
- **ctor** `if(pathId == null)`
- **ctor** `if(lastIndex != -1)`
- **ctor** `lastIndexOf('~')`
- **ctor** `log("Migrating path marker from path %s to use new UUID %s", pathName, pathId)`
- **ctor** `markNeedsSave()`
- **ctor** `markNeedsSave()`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `setParentPath(path)`
- **ctor** `setPathId(pathId)`

