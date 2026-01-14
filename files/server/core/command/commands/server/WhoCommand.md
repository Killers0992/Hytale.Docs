# server/core/command/commands/server/WhoCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/server/WhoCommand.java`

## Types

### class `WhoCommand`

```java
public class WhoCommand extends AbstractAsyncCommand
```

#### Fields

- `Message displayName`
- `DisplayNameComponent displayNameComponent`
- `World> entry`
- `CompletableFuture<Void> future`
- `ObjectArrayList<CompletableFuture<Void>> futures`
- `World>> iterator`
- `Message MESSAGE_COMMANDS_WHO_PLAYER_WITH_DISPLAY_NAME`  
  _final_
- `ObjectArrayList<Message> objectArrayList`
- `Player playerComponent`
- `Collection<PlayerRef> playerRefs`
- `Ref<EntityStore> ref`
- `World world`
- `World> worlds`

#### Methods / Constructors

- **ctor** `add(future)`
- **method** `CompletableFuture<Void> executeAsync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `for(PlayerRef playerRef : playerRefs)`
- **ctor** `getDisplayName()`
- **ctor** `getPlayerRefs()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getValue()`
- **ctor** `getWorlds()`
- **ctor** `hasNext()`
- **ctor** `if(displayName != null)`
- **ctor** `iterator()`
- **ctor** `next()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **ctor** `setPermissionGroup(GameMode.Adventure)`
- **ctor** `super("who", "server.commands.who.desc")`
- **ctor** `translation("server.commands.who.playerWithDisplayName")`
- **method** `public WhoCommand()`

