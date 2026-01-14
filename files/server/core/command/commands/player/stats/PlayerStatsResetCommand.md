# server/core/command/commands/player/stats/PlayerStatsResetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/stats/PlayerStatsResetCommand.java`

## Types

### class `PlayerStatsResetCommand`

```java
public class PlayerStatsResetCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `String entityStat`
- `RequiredArg<String> entityStatNameArg`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `get(context)`
- **method** `public PlayerStatsResetCommand()`
- **ctor** `super("reset", "server.commands.player.stats.reset.desc")`

