# server/core/command/commands/player/PlayerResetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/PlayerResetCommand.java`

## Types

### class `PlayerResetCommand`

```java
public class PlayerResetCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `UUIDComponent uuidComponent`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `public PlayerResetCommand()`
- **ctor** `resetPlayer(playerRef)`
- **ctor** `super("reset", "server.commands.player.reset.desc")`

