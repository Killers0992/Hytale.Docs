# server/npc/commands/NPCThawCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCThawCommand.java`

## Types

### class `NPCThawCommand`

```java
public class NPCThawCommand extends AbstractWorldCommand
```

#### Fields

- `FlagArg allArg`  
  _final_
- `EntityWrappedArg entityArg`  
  _final_
- `Message MESSAGE_COMMANDS_NPC_THAW_ALL`  
  _final_
- `NPCEntity targetNpcComponent`
- `NPCEntity> targetNpcPair`
- `Ref<EntityStore> targetNpcRef`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "unfreeze" })`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `first()`
- **ctor** `getTargetNpc(context, this.entityArg, store)`
- **ctor** `if(targetNpcPair == null)`
- **method** `public NPCThawCommand()`
- **ctor** `second()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_NPC_THAW_ALL)`
- **ctor** `super("thaw", "server.commands.npc.thaw.desc")`
- **ctor** `translation("server.commands.npc.thaw.all")`
- **ctor** `withFlagArg("all", "server.commands.npc.thaw.arg.all")`
- **ctor** `withOptionalArg("entity", "server.commands.entity.entity.desc", ArgTypes.ENTITY_ID)`

