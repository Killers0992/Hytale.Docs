# server/core/command/commands/player/HideCommand$HidePlayerCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/HideCommand$HidePlayerCommand.java`

## Types

### class `HidePlayerCommand`

```java
class HidePlayerCommand extends AbstractAsyncCommand /* */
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

