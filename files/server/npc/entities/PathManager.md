# server/npc/entities/PathManager.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/entities/PathManager.java`

## Types

### class `PathManager`

```java
public class PathManager
```

#### Fields

- `BuilderCodec<PathManager> CODEC`  
  _final_
- `IPath<?> currentPath`  
  _private_
- `UUID currentPathHint`  
  _private_
- `return null`
- `int worldGenId`
- `WorldGenId worldGenIdComponent`
- `WorldPathData worldPathData`

#### Methods / Constructors

- **ctor** `build()`
- **method** `UUID getCurrentPathHint()`  
  _public_
- **method** `IPath<?> getPath(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `getPrefabPath(worldGenId, this.currentPathHint, false)`
- **ctor** `if(this.currentPath == null)`
- **method** `boolean isFollowingPath()`  
  _public_
- **ctor** `return(this.currentPathHint != null || this.currentPath != null)`
- **method** `void setPrefabPath(@Nonnull UUID currentPath, @Nonnull IPrefabPath path)`  
  _public_
- **method** `void setTransientPath(@Nonnull IPath<?> path)`  
  _public_

