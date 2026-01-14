# server/core/event/events/permissions/GroupPermissionChangeEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/event/events/permissions/GroupPermissionChangeEvent.java`

## Types

### class `GroupPermissionChangeEvent`

```java
abstract class GroupPermissionChangeEvent implements IEvent<Void> /* */
```

#### Fields

- `Set<String> addedPermissions`  
  _final_
- `String groupName`  
  _final_
- `Set<String> removedPermissions`  
  _final_

#### Methods / Constructors

- **method** `public Added(@Nonnull String groupName, @Nonnull Set<String> addedPermissions)`
- **method** `Set<String> getAddedPermissions()`  
  _public_
- **method** `String getGroupName()`  
  _public_
- **method** `Set<String> getRemovedPermissions()`  
  _public_
- **method** `protected GroupPermissionChangeEvent(@Nonnull String groupName)`
- **method** `public Removed(@Nonnull String groupName, @Nonnull Set<String> removedPermissions)`
- **ctor** `super(groupName)`
- **ctor** `super(groupName)`
- **ctor** `unmodifiableSet(this.addedPermissions)`
- **ctor** `unmodifiableSet(this.removedPermissions)`

### class `Added`

```java
static class Added extends GroupPermissionChangeEvent /* */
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

### class `Removed`

```java
static class Removed extends GroupPermissionChangeEvent /* */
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

