# server/npc/commands/NPCBlackboardCommand$BlockEventsCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCBlackboardCommand$BlockEventsCommand.java`

## Types

### class `BlockEventsCommand`

```java
public class BlockEventsCommand extends AbstractWorldCommand /* */
```

#### Fields

- `BlockEventView blockEventView`
- `Message msg`
- `NPCEntity npcComponent`
- `String roleName`
- `StringBuilder sb`
- `UUID uuid`
- `UUIDComponent uuidComponent`

#### Methods / Constructors

- **ctor** `append("\n BlockSets:\n")`
- **ctor** `append("\n")`
- **method** `public BlockEventsCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getRoleName()`
- **ctor** `getUuid()`
- **ctor** `getView(BlockEventView.class, 0L)`
- **ctor** `sendMessage(msg)`
- **method** `new StringBuilder("Block Event View:\n")`
- **ctor** `super("blockevents", "server.commands.npc.blackboard.blockevents.desc")`

