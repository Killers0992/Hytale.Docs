# builtin/path/PrefabPathCollection.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/path/PrefabPathCollection.java`

## Types

### class `PrefabPathCollection`

```java
public class PrefabPathCollection
```

#### Fields

- `double dist2`
- `double dist2`
- `int i`
- `HytaleLogger LOGGER`  
  _final_
- `double minDist2`
- `double minDist2`
- `int nameIndex`
- `IPrefabPath nearest`
- `return nearest`
- `IPrefabPath nearest`
- `return nearest`
- `Vector3d nearestWp`
- `return null`
- `IPrefabPath path`
- `return path`
- `IPrefabPath path`
- `IPrefabPath path`
- `IPrefabPath> paths`
- `List<IPrefabPath> paths`  
  _final_
- `Int2ObjectMap<PathSet> pathsByFriendlyName`  
  _final_
- `IPrefabPath removed`
- `PathSet set`
- `PathSet set`
- `int worldgenId`  
  _final_

#### Methods / Constructors

- **ctor** `add(path)`
- **method** `void add(IPrefabPath path)`  
  _public_
- **ctor** `add(path)`
- **ctor** `apply(this.worldgenId, k, name)`
- **ctor** `distanceSquaredTo(nearestWp)`
- **ctor** `for(int i = 0; i < this.paths.size()`
- **method** `void forEach(BiConsumer<UUID, IPrefabPath> consumer)`  
  _public_
- **ctor** `forEach(consumer)`
- **ctor** `forEnclosingClass()`
- **ctor** `get(i)`
- **ctor** `getNearestPath(position, disallowedPaths, componentAccessor)`
- **method** `IPrefabPath getNearestPath(@Nonnull Vector3d position, @Nullable Set<UUID> disallowedPaths, ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `IPrefabPath getNearestPrefabPath(int nameIndex, @Nonnull Vector3d position, Set<UUID> disallowedPaths, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `IPrefabPath getNearestPrefabPath(@Nonnull Vector3d position, @Nullable Set<UUID> disallowedPaths, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `getNearestWaypointPosition(position, componentAccessor)`
- **method** `IPrefabPath getOrConstructPath(@Nonnull UUID id, @Nonnull String name, @Nonnull Int2ObjectConcurrentHashMap.IntBiObjFunction<UUID, String, IPrefabPath> pathGenerator)`  
  _public_
- **ctor** `getOrCreateTagIndex(name)`
- **ctor** `getOrDefault(nameIndex, null)`
- **ctor** `getOrDefault(id, null)`
- **method** `IPrefabPath getPath(UUID id)`  
  _public_
- **ctor** `getPath(id)`
- **ctor** `if(dist2 < minDist2)`
- **ctor** `if(path == null)`
- **ctor** `if(unload)`
- **ctor** `if(dist2 < minDist2)`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `boolean isEmpty()`  
  _public_
- **ctor** `isEmpty()`
- **ctor** `log("Adding path %s.%s", this.worldgenId, k)`
- **ctor** `log("Path %s.%s not found", this.worldgenId, id)`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new ObjectArrayList()`
- **method** `public PrefabPathCollection(int id)`
- **ctor** `remove(id)`
- **ctor** `remove(removed)`
- **method** `void remove(IPrefabPath path)`  
  _public_
- **ctor** `remove(path)`
- **ctor** `removePath(id)`
- **method** `void removePath(UUID id)`  
  _public_
- **method** `void removePathWaypoint(UUID id, int index)`  
  _public_
- **ctor** `removePathWaypoint(id, index, false)`
- **ctor** `removePathWaypoint(id, index, true)`
- **method** `void removePathWaypoint(UUID id, int index, boolean unload)`  
  _private_
- **ctor** `removeWaypoint(index, this.worldgenId)`
- **method** `void unloadPathWaypoint(UUID id, int index)`  
  _public_
- **ctor** `unloadWaypoint(index)`

### class `PathSet`

```java
static class PathSet
```

#### Fields

- `double dist2`
- `int i`
- `double minDist2`
- `IPrefabPath nearest`
- `return nearest`
- `Vector3d nearestWp`
- `IPrefabPath path`
- `List<IPrefabPath> paths`  
  _final_

#### Methods / Constructors

- **method** `void add(IPrefabPath path)`  
  _public_
- **ctor** `add(path)`
- **ctor** `distanceSquaredTo(nearestWp)`
- **ctor** `for(int i = 0; i < this.paths.size()`
- **ctor** `get(i)`
- **method** `IPrefabPath getNearestPath(@Nonnull Vector3d position, @Nullable Set<UUID> disallowedPaths, ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `getNearestWaypointPosition(position, componentAccessor)`
- **ctor** `if(dist2 < minDist2)`
- **method** `new ObjectArrayList()`
- **method** `void remove(IPrefabPath path)`  
  _public_
- **ctor** `remove(path)`

