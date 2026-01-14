# builtin/teleport/commands/teleport/TeleportForwardCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/teleport/commands/teleport/TeleportForwardCommand.java`

## Types

### class `TeleportForwardCommand`

```java
public class TeleportForwardCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `OptionalArg<Integer> countArg`  
  _final_
- `int counter`
- `TeleportHistory history`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `forward(ref, counter)`
- **ctor** `super("forward", "server.commands.teleport.next.desc")`
- **method** `public TeleportForwardCommand()`

