# server/npc/commands/NPCStepCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCStepCommand.java`

## Types

### class `NPCStepCommand`

```java
public class NPCStepCommand extends AbstractWorldCommand /* */
```

#### Fields

- `FlagArg allArg`  
  _final_
- `float dt`
- `OptionalArg<Float> dtArg`  
  _final_
- `EntityWrappedArg entityArg`  
  _final_
- `NPCEntity npc`
- `NPCEntity npcComponent`
- `return npcComponent`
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

- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getNPC(context, store)`
- **method** `NPCEntity getNPC(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store)`  
  _private_
- **ctor** `getReference()`
- **ctor** `getUuid()`
- **ctor** `if(npc == null)`
- **ctor** `if(ref == null)`
- **ctor** `if(npcComponent == null)`
- **method** `public NPCStepCommand()`
- **ctor** `senderAsPlayerRef()`
- **ctor** `super("step", "server.commands.npc.step.desc")`
- **ctor** `withFlagArg("all", "server.commands.npc.step.all")`
- **ctor** `withOptionalArg("entity", "server.commands.entity.entity.desc", ArgTypes.ENTITY_ID)`

