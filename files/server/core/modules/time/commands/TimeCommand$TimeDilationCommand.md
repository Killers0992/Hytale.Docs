# server/core/modules/time/commands/TimeCommand$TimeDilationCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/time/commands/TimeCommand$TimeDilationCommand.java`

## Types

### class `TimeDilationCommand`

```java
class TimeDilationCommand extends AbstractWorldCommand /* */
```

#### Fields

- `float TIME_DILATION_MAX`  
  _final_
- `float TIME_DILATION_MIN`  
  _final_
- `float timeDilation`
- `RequiredArg<Float> timeDilationArg`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `floatValue()`
- **ctor** `setPermissionGroup(null)`
- **ctor** `super("dilation", "server.commands.time.dilation.desc")`
- **method** `public TimeDilationCommand()`

