# server/core/event/events/permissions/GroupPermissionChangeEvent$Added.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/event/events/permissions/GroupPermissionChangeEvent$Added.java`

## Types

### class `Added`

```java
public class Added extends GroupPermissionChangeEvent /* */
```

#### Fields

- `Set<String> addedPermissions`  
  _final_

#### Methods / Constructors

- **method** `public Added(@Nonnull String groupName, @Nonnull Set<String> addedPermissions)`
- **method** `Set<String> getAddedPermissions()`  
  _public_
- **ctor** `super(groupName)`
- **ctor** `unmodifiableSet(this.addedPermissions)`

