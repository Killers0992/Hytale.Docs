# server/core/command/commands/player/stats/PlayerStatsGetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/stats/PlayerStatsGetCommand.java`

## Types

### class `PlayerStatsGetCommand`

```java
public class PlayerStatsGetCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `String entityStat`
- `RequiredArg<String> entityStatNameArg`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `get(context)`
- **method** `public PlayerStatsGetCommand()`
- **ctor** `super("get", "server.commands.player.stats.get.desc")`

