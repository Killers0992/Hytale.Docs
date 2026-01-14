# server/core/event/events/permissions/PlayerGroupEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/event/events/permissions/PlayerGroupEvent.java`

## Types

### class `PlayerGroupEvent`

```java
public class PlayerGroupEvent extends PlayerPermissionChangeEvent /* */
```

#### Fields

- `String groupName`  
  _final_

#### Methods / Constructors

- **method** `public Added(@Nonnull UUID playerUuid, @Nonnull String groupName)`
- **method** `String getGroupName()`  
  _public_
- **method** `public PlayerGroupEvent(@Nonnull UUID playerUuid, @Nonnull String groupName)`
- **method** `public Removed(@Nonnull UUID playerUuid, @Nonnull String groupName)`
- **ctor** `super(playerUuid)`
- **ctor** `super(playerUuid, groupName)`
- **ctor** `super(playerUuid, groupName)`

### class `Added`

```java
static class Added extends PlayerGroupEvent /* */
```

#### Methods / Constructors

- **method** `public Added(@Nonnull UUID playerUuid, @Nonnull String groupName)`
- **ctor** `super(playerUuid, groupName)`

### class `Removed`

```java
static class Removed extends PlayerGroupEvent /* */
```

#### Methods / Constructors

- **method** `public Removed(@Nonnull UUID playerUuid, @Nonnull String groupName)`
- **ctor** `super(playerUuid, groupName)`

