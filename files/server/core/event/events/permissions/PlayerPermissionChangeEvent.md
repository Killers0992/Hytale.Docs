# server/core/event/events/permissions/PlayerPermissionChangeEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/event/events/permissions/PlayerPermissionChangeEvent.java`

## Types

### class `PlayerPermissionChangeEvent`

```java
abstract class PlayerPermissionChangeEvent implements IEvent<Void> /* */
```

#### Fields

- `Set<String> addedPermissions`  
  _final_
- `String groupName`  
  _final_
- `String groupName`  
  _final_
- `UUID playerUuid`  
  _final_
- `Set<String> removedPermissions`  
  _final_

#### Methods / Constructors

- **method** `Set<String> getAddedPermissions()`  
  _public_
- **method** `String getGroupName()`  
  _public_
- **method** `String getGroupName()`  
  _public_
- **method** `UUID getPlayerUuid()`  
  _public_
- **method** `Set<String> getRemovedPermissions()`  
  _public_
- **method** `public GroupAdded(@Nonnull UUID playerUuid, @Nonnull String groupName)`
- **method** `public GroupRemoved(@Nonnull UUID playerUuid, @Nonnull String groupName)`
- **method** `public PermissionsAdded(@Nonnull UUID playerUuid, @Nonnull Set<String> addedPermissions)`
- **method** `public PermissionsRemoved(@Nonnull UUID playerUuid, @Nonnull Set<String> removedPermissions)`
- **method** `protected PlayerPermissionChangeEvent(@Nonnull UUID playerUuid)`
- **ctor** `super(playerUuid)`
- **ctor** `super(playerUuid)`
- **ctor** `super(playerUuid)`
- **ctor** `super(playerUuid)`
- **ctor** `unmodifiableSet(this.addedPermissions)`
- **ctor** `unmodifiableSet(this.removedPermissions)`

### class `PermissionsAdded`

```java
static class PermissionsAdded extends PlayerPermissionChangeEvent /* */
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

### class `PermissionsRemoved`

```java
static class PermissionsRemoved extends PlayerPermissionChangeEvent /* */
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

### class `GroupAdded`

```java
static class GroupAdded extends PlayerPermissionChangeEvent /* */
```

#### Fields

- `String groupName`  
  _final_

#### Methods / Constructors

- **method** `String getGroupName()`  
  _public_
- **method** `public GroupAdded(@Nonnull UUID playerUuid, @Nonnull String groupName)`
- **ctor** `super(playerUuid)`

### class `GroupRemoved`

```java
static class GroupRemoved extends PlayerPermissionChangeEvent /* */
```

#### Fields

- `String groupName`  
  _final_

#### Methods / Constructors

- **method** `String getGroupName()`  
  _public_
- **method** `public GroupRemoved(@Nonnull UUID playerUuid, @Nonnull String groupName)`
- **ctor** `super(playerUuid)`

