# server/npc/commands/NPCFreezeCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCFreezeCommand.java`

## Types

### class `NPCFreezeCommand`

```java
public class NPCFreezeCommand extends AbstractWorldCommand /* */
```

#### Fields

- `FlagArg allArg`  
  _final_
- `EntityWrappedArg entityArg`  
  _final_
- `Ref<EntityStore> ref`
- `String roleName`
- `NPCEntity> targetNpcPair`
- `Ref<EntityStore> targetNpcRef`
- `FlagArg toggleArg`  
  _final_
- `boolean wasFrozen`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `first()`
- **ctor** `getReferenceTo(index)`
- **ctor** `getRoleName()`
- **ctor** `getTargetNpc(context, this.entityArg, store)`
- **ctor** `if(targetNpcPair == null)`
- **ctor** `if(wasFrozen)`
- **method** `public NPCFreezeCommand()`
- **ctor** `super("freeze", "server.commands.npc.freeze.desc")`
- **ctor** `withFlagArg("all", "server.commands.npc.freeze.all")`
- **ctor** `withFlagArg("toggle", "server.commands.npc.freeze.toggle")`
- **ctor** `withOptionalArg("entity", "server.commands.entity.entity.desc", ArgTypes.ENTITY_ID)`

