# server/npc/commands/NPCBlackboardCommand$ReserveCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCBlackboardCommand$ReserveCommand.java`

## Types

### class `ReserveCommand`

```java
public class ReserveCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `EntityWrappedArg entityArg`  
  _final_
- `NPCEntity npcComponent`
- `NPCEntity npcEntity`
- `Ref<EntityStore> npcRef`
- `return null`
- `return null`
- `return null`
- `return null`
- `Player playerComponent`
- `Ref<EntityStore> playerRef`
- `UUID playerUUID`
- `Ref<EntityStore> ref`
- `return ref`
- `RequiredArg<Boolean> reserveArg`  
  _final_
- `UUID uuid`
- `UUIDComponent uuidComponent`
- `UUIDComponent uuidComponent`

#### Methods / Constructors

- **ctor** `addReservation(playerUUID)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getNPCRef(context, store)`
- **method** `Ref<EntityStore> getNPCRef(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store)`  
  _private_
- **ctor** `getUuid()`
- **ctor** `getUuid()`
- **ctor** `if(npcRef == null)`
- **ctor** `if(ref == null)`
- **ctor** `if(ref == null)`
- **ctor** `if(npcComponent == null)`
- **ctor** `removeReservation(playerUUID)`
- **method** `public ReserveCommand()`
- **ctor** `senderAsPlayerRef()`
- **ctor** `super("reserve", "server.commands.npc.blackboard.reserve.desc")`
- **ctor** `withOptionalArg("entity", "server.commands.entity.entity.desc", ArgTypes.ENTITY_ID)`

