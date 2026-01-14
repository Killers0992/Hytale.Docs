# builtin/path/WorldPathData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/path/WorldPathData.java`

## Types

### class `WorldPathData`

```java
public class WorldPathData implements Resource<EntityStore> /* */
```

#### Fields

- `PrefabPathCollection collection`
- `PrefabPathCollection entry`
- `PrefabPathCollection entry`
- `PrefabPathCollection entry`
- `PrefabPathCollection entry`
- `PrefabPathCollection entry`
- `ObjectArrayList<IPrefabPath> list`
- `return null`
- `IPrefabPath path`
- `return path`
- `IPrefabPath path`
- `Int2ObjectMap<PrefabPathCollection> prefabPaths`  
  _final_

#### Methods / Constructors

- **method** `Resource<EntityStore> clone()`  
  _public_
- **ctor** `compact(worldgenId)`
- **method** `void compactPrefabPath(int worldgenId, UUID id)`  
  _public_
- **ctor** `computeIfAbsent(worldgenId, PrefabPathCollection::new)`
- **method** `List<IPrefabPath> getAllPrefabPaths()`  
  _public_
- **method** `IPrefabPath getNearestPrefabPath(int worldgenId, int nameIndex, @Nonnull Vector3d position, Set<UUID> disallowedPaths, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `getNearestPrefabPath(nameIndex, position, disallowedPaths, componentAccessor)`
- **method** `IPrefabPath getNearestPrefabPath(int worldgenId, @Nonnull Vector3d position, Set<UUID> disallowedPaths, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `getNearestPrefabPath(position, disallowedPaths, componentAccessor)`
- **ctor** `getOrConstructPath(id, name, pathGenerator)`
- **method** `IPrefabPath getOrConstructPrefabPath(int worldgenId, @Nonnull UUID id, @Nonnull String name, @Nonnull Int2ObjectConcurrentHashMap.IntBiObjFunction<UUID, String, IPrefabPath> pathGenerator)`  
  _public_
- **ctor** `getPath(id)`
- **method** `IPrefabPath getPrefabPath(int worldgenId, UUID id, boolean ignoreLoadState)`  
  _public_
- **ctor** `getPrefabPath(worldgenId, id, true)`
- **ctor** `getPrefabPathCollection(worldgenId)`
- **ctor** `getPrefabPathCollection(worldgenId)`
- **ctor** `getPrefabPathCollection(worldgenId)`
- **ctor** `getPrefabPathCollection(worldgenId)`
- **ctor** `getPrefabPathCollection(worldgenId)`
- **ctor** `getPrefabPathCollection(worldgenId)`
- **method** `PrefabPathCollection getPrefabPathCollection(int worldgenId)`  
  _public_
- **method** `WorldPathData> getResourceType()`
- **ctor** `getWorldPathDataResourceType()`
- **ctor** `if(path == null)`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `new ObjectArrayList()`
- **ctor** `remove(worldgenId)`
- **ctor** `remove(worldgenId)`
- **ctor** `remove(worldgenId)`
- **ctor** `removePath(id)`
- **ctor** `removePathWaypoint(id, index)`
- **method** `void removePrefabPath(int worldgenId, UUID id)`  
  _public_
- **method** `void removePrefabPathWaypoint(int worldgenId, UUID id, int index)`  
  _public_
- **ctor** `unloadPathWaypoint(id, index)`
- **method** `void unloadPrefabPathWaypoint(int worldgenId, UUID id, int index)`  
  _public_
- **method** `new UnsupportedOperationException("Not implemented!")`

