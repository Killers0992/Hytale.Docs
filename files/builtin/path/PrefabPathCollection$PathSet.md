# builtin/path/PrefabPathCollection$PathSet.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/path/PrefabPathCollection$PathSet.java`

## Types

### class `PathSet`

```java
class PathSet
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

