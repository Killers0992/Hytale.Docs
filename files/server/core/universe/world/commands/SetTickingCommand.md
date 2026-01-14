# server/core/universe/world/commands/SetTickingCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/commands/SetTickingCommand.java`

## Types

### class `SetTickingCommand`

```java
public class SetTickingCommand extends AbstractWorldCommand /* */
```

#### Fields

- `boolean isTicking`
- `RequiredArg<Boolean> tickingArg`  
  _final_

#### Methods / Constructors

- **ctor** `booleanValue()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `setTicking(isTicking)`
- **method** `public SetTickingCommand()`
- **ctor** `super("setticking", "server.commands.setticking.desc")`

