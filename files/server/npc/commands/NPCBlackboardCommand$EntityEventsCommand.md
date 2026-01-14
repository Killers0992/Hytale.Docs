# server/npc/commands/NPCBlackboardCommand$EntityEventsCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCBlackboardCommand$EntityEventsCommand.java`

## Types

### class `EntityEventsCommand`

```java
public class EntityEventsCommand extends AbstractWorldCommand /* */
```

#### Fields

- `Message msg`
- `NPCEntity npcComponent`
- `String roleName`
- `StringBuilder sb`
- `UUID uuid`
- `UUIDComponent uuidComponent`
- `EntityEventView view`

#### Methods / Constructors

- **ctor** `append("\n NPCGroups:\n")`
- **ctor** `append("\n")`
- **method** `public EntityEventsCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getRoleName()`
- **ctor** `getUuid()`
- **ctor** `getView(EntityEventView.class, 0L)`
- **ctor** `sendMessage(msg)`
- **method** `new StringBuilder("Entity Event View:\n")`
- **ctor** `super("entityevents", "server.commands.npc.blackboard.entityevents.desc")`

