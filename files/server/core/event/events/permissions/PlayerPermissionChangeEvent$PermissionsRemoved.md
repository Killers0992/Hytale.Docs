# server/core/event/events/permissions/PlayerPermissionChangeEvent$PermissionsRemoved.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/event/events/permissions/PlayerPermissionChangeEvent$PermissionsRemoved.java`

## Types

### class `PermissionsRemoved`

```java
public class PermissionsRemoved extends PlayerPermissionChangeEvent /* */
```

#### Fields

- `Set<String> removedPermissions`  
  _final_

#### Methods / Constructors

- **method** `Set<String> getRemovedPermissions()`  
  _public_
- **method** `public PermissionsRemoved(@Nonnull UUID playerUuid, @Nonnull Set<String> removedPermissions)`
- **ctor** `super(playerUuid)`
- **ctor** `unmodifiableSet(this.removedPermissions)`

