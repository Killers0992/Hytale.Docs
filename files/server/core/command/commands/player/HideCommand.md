# server/core/command/commands/player/HideCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/HideCommand.java`

## Types

### class `HideCommand`

```java
public class HideCommand extends AbstractCommandCollection /* */
```

#### Fields

- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `Player playerComponent`
- `Player playerComponent`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `UUID playerUuid`
- `UUID playerUuid`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `OptionalArg<PlayerRef> targetArg`  
  _final_
- `OptionalArg<PlayerRef> targetArg`  
  _final_
- `Player targetPlayerComponent`
- `Player targetPlayerComponent`
- `PlayerRef targetPlayerRef`
- `PlayerRef targetPlayerRef`
- `Ref<EntityStore> targetRef`
- `Ref<EntityStore> targetRef`
- `Store<EntityStore> targetStore`
- `Store<EntityStore> targetStore`
- `UUIDComponent uuidComponent`
- `UUIDComponent uuidComponent`
- `World world`
- `World world`

#### Methods / Constructors

- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _protected_
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _protected_
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getUuid()`
- **ctor** `getUuid()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `HideAllCommand()`
- **method** `public HideCommand()`
- **ctor** `hidePlayer(playerUuid)`
- **ctor** `HidePlayerCommand()`
- **ctor** `if(playerComponent == null)`
- **ctor** `if(uuidComponent == null)`
- **ctor** `if(targetPlayerComponent == null)`
- **ctor** `if(playerComponent == null)`
- **ctor** `if(uuidComponent == null)`
- **ctor** `if(targetPlayerComponent == null)`
- **ctor** `ShowAllCommand()`
- **ctor** `showPlayer(playerUuid)`
- **ctor** `ShowPlayerCommand()`
- **ctor** `super("hide", "server.commands.hide.desc")`
- **ctor** `super("server.commands.hide.player.desc")`
- **ctor** `super("show", "server.commands.hide.showPlayer.desc")`
- **ctor** `super("all", "server.commands.hide.all.desc")`
- **ctor** `super("showall", "server.commands.hide.showAll.desc")`

### class `HidePlayerCommand`

```java
static class HidePlayerCommand extends AbstractAsyncCommand /* */
```

#### Fields

- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `Player playerComponent`
- `PlayerRef playerRef`
- `UUID playerUuid`
- `Ref<EntityStore> ref`
- `Store<EntityStore> store`
- `OptionalArg<PlayerRef> targetArg`  
  _final_
- `Player targetPlayerComponent`
- `PlayerRef targetPlayerRef`
- `Ref<EntityStore> targetRef`
- `Store<EntityStore> targetStore`
- `UUIDComponent uuidComponent`
- `World world`

#### Methods / Constructors

- **ctor** `completedFuture(null)`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getUuid()`
- **ctor** `getWorld()`
- **ctor** `hidePlayer(playerUuid)`
- **ctor** `HidePlayerCommand()`
- **ctor** `if(playerComponent == null)`
- **ctor** `if(uuidComponent == null)`
- **ctor** `if(targetPlayerComponent == null)`
- **ctor** `super("server.commands.hide.player.desc")`

### class `ShowPlayerCommand`

```java
static class ShowPlayerCommand extends AbstractAsyncCommand /* */
```

#### Fields

- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `Player playerComponent`
- `PlayerRef playerRef`
- `UUID playerUuid`
- `Ref<EntityStore> ref`
- `Store<EntityStore> store`
- `OptionalArg<PlayerRef> targetArg`  
  _final_
- `Player targetPlayerComponent`
- `PlayerRef targetPlayerRef`
- `Ref<EntityStore> targetRef`
- `Store<EntityStore> targetStore`
- `UUIDComponent uuidComponent`
- `World world`

#### Methods / Constructors

- **ctor** `completedFuture(null)`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getUuid()`
- **ctor** `getWorld()`
- **ctor** `if(playerComponent == null)`
- **ctor** `if(uuidComponent == null)`
- **ctor** `if(targetPlayerComponent == null)`
- **ctor** `showPlayer(playerUuid)`
- **ctor** `ShowPlayerCommand()`
- **ctor** `super("show", "server.commands.hide.showPlayer.desc")`

### class `HideAllCommand`

```java
static class HideAllCommand extends CommandBase /* */
```

#### Methods / Constructors

- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `HideAllCommand()`
- **ctor** `super("all", "server.commands.hide.all.desc")`

### class `ShowAllCommand`

```java
static class ShowAllCommand extends CommandBase /* */
```

#### Methods / Constructors

- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `ShowAllCommand()`
- **ctor** `super("showall", "server.commands.hide.showAll.desc")`

