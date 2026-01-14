# server/core/modules/debug/commands/DebugShapeClearCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/debug/commands/DebugShapeClearCommand.java`

## Types

### class `DebugShapeClearCommand`

```java
public class DebugShapeClearCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_DEBUG_SHAPE_CLEAR_SUCCESS`  
  _final_

#### Methods / Constructors

- **ctor** `clear(world)`
- **method** `public DebugShapeClearCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `sendMessage(MESSAGE_COMMANDS_DEBUG_SHAPE_CLEAR_SUCCESS)`
- **ctor** `super("clear", "server.commands.debug.shape.clear.desc")`
- **ctor** `translation("server.commands.debug.shape.clear.success")`

