# server/core/event/events/permissions/PlayerPermissionChangeEvent$PermissionsAdded.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/event/events/permissions/PlayerPermissionChangeEvent$PermissionsAdded.java`

## Types

### class `PermissionsAdded`

```java
public class PermissionsAdded extends PlayerPermissionChangeEvent /* */
```

#### Fields

- `Set<String> addedPermissions`  
  _final_

#### Methods / Constructors

- **method** `Set<String> getAddedPermissions()`  
  _public_
- **method** `public PermissionsAdded(@Nonnull UUID playerUuid, @Nonnull Set<String> addedPermissions)`
- **ctor** `super(playerUuid)`
- **ctor** `unmodifiableSet(this.addedPermissions)`

