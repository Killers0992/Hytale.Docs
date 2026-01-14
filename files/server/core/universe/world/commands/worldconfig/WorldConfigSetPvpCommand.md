# server/core/universe/world/commands/worldconfig/WorldConfigSetPvpCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/commands/worldconfig/WorldConfigSetPvpCommand.java`

## Types

### class `WorldConfigSetPvpCommand`

```java
public class WorldConfigSetPvpCommand extends AbstractWorldCommand /* */
```

#### Fields

- `boolean isPvpEnabled`
- `RequiredArg<Boolean> stateArg`  
  _final_
- `WorldConfig worldConfig`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getWorldConfig()`
- **ctor** `markChanged()`
- **ctor** `setPvpEnabled(isPvpEnabled)`
- **ctor** `super("pvp", "server.commands.setpvp.desc")`
- **method** `public WorldConfigSetPvpCommand()`

