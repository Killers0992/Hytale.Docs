# builtin/teleport/commands/teleport/TeleportHistoryCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/teleport/commands/teleport/TeleportHistoryCommand.java`

## Types

### class `TeleportHistoryCommand`

```java
public class TeleportHistoryCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `int backSize`
- `int forwardSize`
- `TeleportHistory history`
- `Message MESSAGE_COMMANDS_TELEPORT_HISTORY_EMPTY`  
  _final_
- `Message MESSAGE_COMMANDS_TELEPORT_HISTORY_INFO`  
  _final_
- `PlayerRef playerRefComponent`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getBackSize()`
- **ctor** `getForwardSize()`
- **ctor** `if(backSize == 0 && forwardSize == 0)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_TELEPORT_HISTORY_EMPTY)`
- **ctor** `super("history", "server.commands.teleport.dump.desc")`
- **method** `public TeleportHistoryCommand()`
- **ctor** `translation("server.commands.teleport.history.empty")`
- **ctor** `translation("server.commands.teleport.history.info")`

