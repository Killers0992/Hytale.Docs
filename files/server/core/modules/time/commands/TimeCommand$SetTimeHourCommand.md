# server/core/modules/time/commands/TimeCommand$SetTimeHourCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/time/commands/TimeCommand$SetTimeHourCommand.java`

## Types

### class `SetTimeHourCommand`

```java
class SetTimeHourCommand extends AbstractWorldCommand /* */
```

#### Fields

- `float time`
- `RequiredArg<Float> timeArg`  
  _final_
- `WorldTimeResource worldTimeResource`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `floatValue()`
- **ctor** `setPermissionGroup(null)`
- **method** `public SetTimeHourCommand()`
- **ctor** `super("server.commands.time.set.desc")`

