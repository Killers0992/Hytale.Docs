# server/core/command/commands/world/entity/EntityNameplateCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/entity/EntityNameplateCommand.java`

## Types

### class `EntityNameplateCommand`

```java
public class EntityNameplateCommand extends AbstractWorldCommand /* */
```

#### Fields

- `EntityWrappedArg entityArg`  
  _final_
- `EntityWrappedArg entityArg`  
  _final_
- `Ref<EntityStore> entityRef`
- `Ref<EntityStore> entityRef`
- `Message MESSAGE_COMMANDS_ENTITY_NAMEPLATE_REMOVED`  
  _final_
- `Message MESSAGE_COMMANDS_ENTITY_NAMEPLATE_UPDATED`  
  _final_
- `Message MESSAGE_GENERAL_NO_ENTITY_IN_VIEW`  
  _final_
- `Message MESSAGE_GENERAL_NO_ENTITY_IN_VIEW`  
  _final_
- `String text`
- `RequiredArg<String> textArg`  
  _final_

#### Methods / Constructors

- **method** `public EntityNameplateCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `get(context)`
- **method** `public Remove()`
- **ctor** `sendMessage(MESSAGE_GENERAL_NO_ENTITY_IN_VIEW)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ENTITY_NAMEPLATE_UPDATED)`
- **ctor** `sendMessage(MESSAGE_GENERAL_NO_ENTITY_IN_VIEW)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ENTITY_NAMEPLATE_REMOVED)`
- **ctor** `setText(text)`
- **ctor** `super("nameplate", "server.commands.entity.nameplate.desc")`
- **ctor** `super("server.commands.entity.nameplate.remove.desc")`
- **ctor** `translation("server.general.noEntityInView")`
- **ctor** `translation("server.commands.entity.nameplate.updated")`
- **ctor** `translation("server.general.noEntityInView")`
- **ctor** `translation("server.commands.entity.nameplate.removed")`
- **ctor** `withOptionalArg("entity", "server.commands.entity.nameplate.entity.desc", ArgTypes.ENTITY_ID)`
- **ctor** `withOptionalArg("entity", "server.commands.entity.nameplate.entity.desc", ArgTypes.ENTITY_ID)`

### class `Remove`

```java
static class Remove extends AbstractWorldCommand /* */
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

