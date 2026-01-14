# server/core/modules/camera/FlyCameraModule.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/camera/FlyCameraModule.java`

## Types

### class `FlyCameraModule`

```java
public class FlyCameraModule extends JavaPlugin /* */
```

#### Fields

- `EventBus eventBus`
- `String groupName`
- `Set<String> groups`
- `boolean hasPermission`
- `PluginManifest MANIFEST`  
  _final_
- `PermissionsModule permissionsModule`
- `PlayerRef playerRef`
- `UUID uuid`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `checkAndEnforceFlyCameraPermission(uuid)`
- **method** `void checkAndEnforceFlyCameraPermission(@Nonnull UUID uuid)`  
  _private_
- **method** `public FlyCameraModule(@Nonnull JavaPluginInit init)`
- **ctor** `get()`
- **ctor** `getEventBus()`
- **ctor** `getGroupName()`
- **ctor** `getGroupsForUser(uuid)`
- **ctor** `getPlayer(uuid)`
- **ctor** `getUuid()`
- **method** `void handleGroupPermissionsRemoved(@Nonnull GroupPermissionChangeEvent.Removed event)`  
  _private_
- **method** `void handlePlayerGroupRemoved(@Nonnull PlayerGroupEvent.Removed event)`  
  _private_
- **method** `void handlePlayerPermissionsRemoved(@Nonnull PlayerPermissionChangeEvent.PermissionsRemoved event)`  
  _private_
- **ctor** `hasPermission(uuid, "hytale.camera.flycam")`
- **ctor** `if(playerRef == null)`
- **ctor** `register(PlayerPermissionChangeEvent.PermissionsRemoved.class, this::handlePlayerPermissionsRemoved)`
- **ctor** `register(PlayerGroupEvent.Removed.class, this::handlePlayerGroupRemoved)`
- **ctor** `register(GroupPermissionChangeEvent.Removed.class, this::handleGroupPermissionsRemoved)`
- **method** `void setup()`  
  _protected_
- **ctor** `super(init)`

