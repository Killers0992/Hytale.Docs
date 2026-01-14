# server/npc/commands/NPCBlackboardCommand$ReservationCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCBlackboardCommand$ReservationCommand.java`

## Types

### class `ReservationCommand`

```java
public class ReservationCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Blackboard blackBoardResource`
- `EntityWrappedArg entityArg`  
  _final_
- `NPCEntity npcComponent`
- `NPCEntity npcEntity`
- `Ref<EntityStore> npcRef`
- `return null`
- `return null`
- `return null`
- `return null`
- `Ref<EntityStore> playerRef`
- `Ref<EntityStore> ref`
- `return ref`
- `ReservationStatus reservationStatus`
- `InteractionView reservationView`
- `UUID uuid`
- `UUIDComponent uuidComponent`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getNPCRef(context, store)`
- **method** `Ref<EntityStore> getNPCRef(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store)`  
  _private_
- **ctor** `getUuid()`
- **ctor** `getView(InteractionView.class, 0L)`
- **ctor** `if(npcRef == null)`
- **ctor** `if(ref == null)`
- **ctor** `if(ref == null)`
- **ctor** `if(npcComponent == null)`
- **method** `public ReservationCommand()`
- **ctor** `senderAsPlayerRef()`
- **ctor** `super("reservation", "server.commands.npc.blackboard.reservation.desc")`
- **ctor** `withOptionalArg("entity", "server.commands.entity.entity.desc", ArgTypes.ENTITY_ID)`

