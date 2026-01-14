# server/core/command/commands/world/entity/EntityCloneCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/entity/EntityCloneCommand.java`

## Types

### class `EntityCloneCommand`

```java
public class EntityCloneCommand extends AbstractWorldCommand /* */
```

#### Fields

- `Holder<EntityStore> copy`
- `Holder<EntityStore> copy`
- `int count`
- `< count`
- `DefaultArg<Integer> countArg`  
  _final_
- `EntityWrappedArg entityArg`  
  _final_
- `Ref<EntityStore> entityRef`
- `int i`
- `Message MESSAGE_COMMANDS_ENTITY_CLONE_CLONED`  
  _final_
- `Message MESSAGE_GENERAL_NO_ENTITY_IN_VIEW`  
  _final_
- `CommandSender sender`

#### Methods / Constructors

- **ctor** `addEntity(copy, AddReason.SPAWN)`
- **ctor** `addEntity(copy, AddReason.SPAWN)`
- **method** `void cloneEntity(@Nonnull CommandSender sender, @Nonnull Ref<EntityStore> entityReference, @Nonnull Store<EntityStore> store)`  
  _static_
- **ctor** `copyEntity(entityRef)`
- **ctor** `copyEntity(entityReference)`
- **method** `public EntityCloneCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `for(int i = 0; i < count; i++)`
- **ctor** `if(count == 1)`
- **ctor** `intValue()`
- **ctor** `sender()`
- **ctor** `sendMessage(MESSAGE_GENERAL_NO_ENTITY_IN_VIEW)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ENTITY_CLONE_CLONED)`
- **ctor** `super("clone", "server.commands.entity.clone.desc")`
- **ctor** `translation("server.general.noEntityInView")`
- **ctor** `translation("server.commands.entity.clone.cloned")`
- **ctor** `withOptionalArg("entity", "server.commands.entity.clone.entity.desc", ArgTypes.ENTITY_ID)`

