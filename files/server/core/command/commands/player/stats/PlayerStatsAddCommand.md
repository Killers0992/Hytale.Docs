# server/core/command/commands/player/stats/PlayerStatsAddCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/stats/PlayerStatsAddCommand.java`

## Types

### class `PlayerStatsAddCommand`

```java
public class PlayerStatsAddCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `String entityStat`
- `RequiredArg<String> entityStatNameArg`  
  _final_
- `int statAmount`
- `RequiredArg<Integer> statAmountArg`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `intValue()`
- **method** `public PlayerStatsAddCommand()`
- **ctor** `super("add", "server.commands.player.stats.add.desc")`

