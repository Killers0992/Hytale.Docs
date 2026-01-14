# server/core/command/commands/world/entity/EntityNameplateCommand$Remove.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/entity/EntityNameplateCommand$Remove.java`

## Types

### class `Remove`

```java
public class Remove extends AbstractWorldCommand /* */
```

#### Fields

- `EntityWrappedArg entityArg`  
  _final_
- `Ref<EntityStore> entityRef`
- `Message MESSAGE_COMMANDS_ENTITY_NAMEPLATE_REMOVED`  
  _final_
- `Message MESSAGE_GENERAL_NO_ENTITY_IN_VIEW`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `public Remove()`
- **ctor** `sendMessage(MESSAGE_GENERAL_NO_ENTITY_IN_VIEW)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ENTITY_NAMEPLATE_REMOVED)`
- **ctor** `super("server.commands.entity.nameplate.remove.desc")`
- **ctor** `translation("server.general.noEntityInView")`
- **ctor** `translation("server.commands.entity.nameplate.removed")`
- **ctor** `withOptionalArg("entity", "server.commands.entity.nameplate.entity.desc", ArgTypes.ENTITY_ID)`

