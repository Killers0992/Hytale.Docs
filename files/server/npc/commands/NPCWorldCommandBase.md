# server/npc/commands/NPCWorldCommandBase.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCWorldCommandBase.java`

## Types

### class `NPCWorldCommandBase`

```java
abstract class NPCWorldCommandBase extends AbstractWorldCommand /* */
```

#### Fields

- `EntityWrappedArg entityArg`  
  _final_
- `Message MESSAGE_COMMANDS_ERRORS_NO_ENTITY_IN_VIEW`  
  _final_
- `Message MESSAGE_COMMANDS_ERRORS_PLAYER_OR_ARG`  
  _final_
- `NPCEntity npc`
- `NPCEntity npcComponent`
- `return npcComponent`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `Ref<EntityStore> playerRef`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `UUID uuid`
- `UUIDComponent uuidComponent`

#### Methods / Constructors

- **method** `return ensureIsNPC(context, store, ref)`
- **method** `NPCEntity ensureIsNPC(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, Ref<EntityStore> ref)`  
  _static_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `execute(context, npc, world, store, ref)`
- **method** `void execute(@Nonnull CommandContext paramCommandContext, @Nonnull NPCEntity paramNPCEntity, @Nonnull World paramWorld, @Nonnull Store<EntityStore> paramStore, @Nonnull Ref<EntityStore> paramRef)`  
  _abstract_
- **ctor** `getNPC(context, store)`
- **method** `NPCEntity getNPC(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store)`  
  _private_
- **ctor** `getReference()`
- **ctor** `getUuid()`
- **ctor** `if(npc == null)`
- **ctor** `if(ref == null)`
- **ctor** `if(npcComponent == null)`
- **ctor** `isValid()`
- **method** `public NPCWorldCommandBase(@Nonnull String name, @Nonnull String description)`
- **method** `public NPCWorldCommandBase(@Nonnull String name, @Nonnull String description, boolean requiresConfirmation)`
- **method** `public NPCWorldCommandBase(@Nonnull String description)`
- **ctor** `param("option", "entity")`
- **ctor** `param("option", "entity")`
- **ctor** `senderAsPlayerRef()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_OR_ARG)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_NO_ENTITY_IN_VIEW)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_ERRORS_PLAYER_OR_ARG)`
- **ctor** `super(name, description)`
- **ctor** `super(name, description, requiresConfirmation)`
- **ctor** `super(description)`
- **ctor** `withOptionalArg("entity", "server.commands.entity.entity.desc", ArgTypes.ENTITY_ID)`

