# server/core/command/commands/world/entity/EntityDumpCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/entity/EntityDumpCommand.java`

## Types

### class `EntityDumpCommand`

```java
public class EntityDumpCommand extends AbstractWorldCommand /* */
```

#### Fields

- `BsonDocument document`
- `EntityWrappedArg entityArg`  
  _final_
- `Ref<EntityStore> entityRef`
- `Holder<EntityStore> holder`
- `Message MESSAGE_COMMANDS_ENTITY_DUMP_DUMP_DONE`  
  _final_
- `Message MESSAGE_GENERAL_NO_ENTITY_IN_VIEW`  
  _final_

#### Methods / Constructors

- **ctor** `copyEntity(entityRef)`
- **method** `public EntityDumpCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `sendMessage(MESSAGE_GENERAL_NO_ENTITY_IN_VIEW)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ENTITY_DUMP_DUMP_DONE)`
- **ctor** `serialize(holder)`
- **ctor** `super("dump", "server.commands.entity.dump.desc")`
- **ctor** `translation("server.general.noEntityInView")`
- **ctor** `translation("server.commands.entity.dump.dumpDone")`
- **ctor** `withOptionalArg("entity", "server.commands.entity.dump.entity.desc", ArgTypes.ENTITY_ID)`

