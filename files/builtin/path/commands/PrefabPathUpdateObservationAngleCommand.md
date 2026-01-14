# builtin/path/commands/PrefabPathUpdateObservationAngleCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/path/commands/PrefabPathUpdateObservationAngleCommand.java`

## Types

### class `PrefabPathUpdateObservationAngleCommand`

```java
public class PrefabPathUpdateObservationAngleCommand extends AbstractWorldCommand /* */
```

#### Fields

- `RequiredArg<Float> angleArg`  
  _final_
- `Float angleDegrees`
- `EntityWrappedArg entityIdArg`  
  _final_
- `Ref<EntityStore> entityRef`
- `PatrolPathMarkerEntity marker`
- `Ref<EntityStore> playerRef`
- `Ref<EntityStore> ref`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `if(playerRef == null)`
- **ctor** `if(entityRef == null)`
- **ctor** `if(marker == null)`
- **ctor** `markNeedsSave()`
- **method** `public PrefabPathUpdateObservationAngleCommand()`
- **ctor** `senderAsPlayerRef()`
- **ctor** `super("observationAngle", "server.commands.npcpath.update.observationAngle.desc")`
- **ctor** `withOptionalArg("entityId", "server.commands.npcpath.update.observationAngle.entityId.desc", ArgTypes.ENTITY_ID)`

