# server/core/event/events/permissions/GroupPermissionChangeEvent$Removed.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/event/events/permissions/GroupPermissionChangeEvent$Removed.java`

## Types

### class `Removed`

```java
public class Removed extends GroupPermissionChangeEvent /* */
```

#### Fields

- `Set<String> removedPermissions`  
  _final_

#### Methods / Constructors

- **method** `Set<String> getRemovedPermissions()`  
  _public_
- **method** `public Removed(@Nonnull String groupName, @Nonnull Set<String> removedPermissions)`
- **ctor** `super(groupName)`
- **ctor** `unmodifiableSet(this.removedPermissions)`

