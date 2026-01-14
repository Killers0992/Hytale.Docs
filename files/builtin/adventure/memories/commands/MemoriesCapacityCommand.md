# builtin/adventure/memories/commands/MemoriesCapacityCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/memories/commands/MemoriesCapacityCommand.java`

## Types

### class `MemoriesCapacityCommand`

```java
public class MemoriesCapacityCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Integer capacity`
- `RequiredArg<Integer> capacityArg`  
  _final_
- `PacketHandler playerConnection`
- `PlayerMemories playerMemories`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getPacketHandler()`
- **method** `public MemoriesCapacityCommand()`
- **ctor** `super("capacity", "server.commands.memories.capacity.desc")`

