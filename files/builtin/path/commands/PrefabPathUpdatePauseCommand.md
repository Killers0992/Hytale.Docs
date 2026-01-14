# builtin/path/commands/PrefabPathUpdatePauseCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/path/commands/PrefabPathUpdatePauseCommand.java`

## Types

### class `PrefabPathUpdatePauseCommand`

```java
public class PrefabPathUpdatePauseCommand extends AbstractWorldCommand /* */
```

#### Fields

- `EntityWrappedArg entityIdArg`  
  _final_
- `Ref<EntityStore> entityRef`
- `PatrolPathMarkerEntity patrolPathMarkerComponent`
- `Double pauseTime`
- `RequiredArg<Double> pauseTimeArg`  
  _final_
- `Ref<EntityStore> playerRef`
- `Ref<EntityStore> ref`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `if(playerRef == null)`
- **ctor** `if(entityRef == null)`
- **ctor** `if(patrolPathMarkerComponent == null)`
- **method** `public PrefabPathUpdatePauseCommand()`
- **ctor** `senderAsPlayerRef()`
- **ctor** `super("pause", "server.commands.npcpath.update.pause.desc")`
- **ctor** `withOptionalArg("entityId", "server.commands.npcpath.update.pause.entityId.desc", ArgTypes.ENTITY_ID)`

