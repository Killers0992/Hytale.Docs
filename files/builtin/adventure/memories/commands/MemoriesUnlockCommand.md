# builtin/adventure/memories/commands/MemoriesUnlockCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/memories/commands/MemoriesUnlockCommand.java`

## Types

### class `MemoriesUnlockCommand`

```java
public class MemoriesUnlockCommand extends AbstractWorldCommand /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_MEMORIES_UNLOCK_ALL_SUCCESS`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `public MemoriesUnlockCommand()`
- **ctor** `recordAllMemories()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_MEMORIES_UNLOCK_ALL_SUCCESS)`
- **ctor** `super("unlockAll", "server.commands.memories.unlockAll.desc")`
- **ctor** `translation("server.commands.memories.unlockAll.success")`

