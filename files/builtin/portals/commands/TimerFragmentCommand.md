# builtin/portals/commands/TimerFragmentCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/portals/commands/TimerFragmentCommand.java`

## Types

### class `TimerFragmentCommand`

```java
public class TimerFragmentCommand extends PortalWorldCommandBase
```

#### Fields

- `int before`
- `int desired`
- `RequiredArg<Integer> remainingSecondsArg`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull PortalWorld portalWorld, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getRemainingSeconds(world)`
- **ctor** `intValue()`
- **ctor** `setRemainingSeconds(world, desired)`
- **ctor** `super("timer", "server.commands.fragment.timer.desc")`
- **method** `public TimerFragmentCommand()`

