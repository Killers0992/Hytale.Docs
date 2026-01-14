# server/core/command/commands/player/stats/PlayerStatsSetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/stats/PlayerStatsSetCommand.java`

## Types

### class `PlayerStatsSetCommand`

```java
public class PlayerStatsSetCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `String entityStat`
- `RequiredArg<String> entityStatNameArg`  
  _final_
- `int newStatValue`
- `RequiredArg<Integer> statValueArg`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `intValue()`
- **method** `public PlayerStatsSetCommand()`
- **ctor** `super("set", "server.commands.player.stats.set.desc")`

