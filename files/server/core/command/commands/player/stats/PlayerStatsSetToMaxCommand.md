# server/core/command/commands/player/stats/PlayerStatsSetToMaxCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/player/stats/PlayerStatsSetToMaxCommand.java`

## Types

### class `PlayerStatsSetToMaxCommand`

```java
public class PlayerStatsSetToMaxCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `String entityStat`
- `RequiredArg<String> entityStatNameArg`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `get(context)`
- **method** `public PlayerStatsSetToMaxCommand()`
- **ctor** `super("settomax", "server.commands.player.stats.settomax.desc")`

