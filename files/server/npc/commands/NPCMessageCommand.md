# server/npc/commands/NPCMessageCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCMessageCommand.java`

## Types

### class `NPCMessageCommand`

```java
public class NPCMessageCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `FlagArg allArg`  
  _final_
- `BeaconSupport beaconSupport`
- `BeaconSupport beaconSupportComponent`
- `EntityWrappedArg entityArg`  
  _final_
- `double expiration`
- `OptionalArg<Double> expirationTimeArg`  
  _final_
- `RequiredArg<String> messageArg`  
  _final_
- `String msg`
- `NPCEntity> targetNpcPair`
- `Ref<EntityStore> targetNpcRef`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `first()`
- **ctor** `get(context)`
- **ctor** `getTargetNpc(context, this.entityArg, store)`
- **ctor** `if(beaconSupport != null)`
- **ctor** `if(targetNpcPair == null)`
- **method** `public NPCMessageCommand()`
- **ctor** `postMessage(msg, ref, expiration)`
- **ctor** `postMessage(msg, ref, expiration)`
- **ctor** `super("message", "server.commands.npc.message.desc")`
- **ctor** `withFlagArg("all", "server.commands.npc.message.all")`
- **ctor** `withOptionalArg("entity", "server.commands.entity.entity.desc", ArgTypes.ENTITY_ID)`

