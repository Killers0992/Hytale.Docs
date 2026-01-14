# server/core/universe/world/commands/world/tps/WorldTpsCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/commands/world/tps/WorldTpsCommand.java`

## Types

### class `WorldTpsCommand`

```java
public class WorldTpsCommand extends AbstractWorldCommand /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_WORLD_TPS_SET_INVALID`  
  _final_
- `Message MESSAGE_COMMANDS_WORLD_TPS_SET_SUCCESS`  
  _final_
- `double newMs`
- `int newTickRate`
- `RequiredArg<Integer> tickRateArg`  
  _final_

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "tickrate" })`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `if(newTickRate <= 0 || newTickRate > 2048)`
- **ctor** `intValue()`
- **ctor** `setTps(newTickRate)`
- **ctor** `super("tps", "server.commands.world.tps.desc")`
- **ctor** `translation("server.commands.world.tps.set.success")`
- **ctor** `translation("server.commands.world.tps.set.invalid")`
- **method** `public WorldTpsCommand()`

