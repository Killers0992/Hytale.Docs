# server/spawning/commands/SpawnMarkersCommand$Add.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/commands/SpawnMarkersCommand$Add.java`

## Types

### class `Add`

```java
class Add extends AbstractPlayerCommand /* */
```

#### Fields

- `Message COMMANDS_ERRORS_PLAYER_ONLY`  
  _final_
- `FlagArg flipArg`  
  _final_
- `Holder<EntityStore> holder`
- `SpawnMarker marker`
- `RequiredArg<SpawnMarker> markerArg`  
  _final_
- `Model model`
- `TransformComponent spawnerTransformComponent`
- `SpawnMarkerEntity spawnMarker`
- `Ref<EntityStore> spawnMarkerRef`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **method** `public Add()`
- **ctor** `addEntity(holder, AddReason.SPAWN)`
- **ctor** `clone()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `flipRotationOnAxis(Axis.Y)`
- **method** `new GeneralCommandException(COMMANDS_ERRORS_PLAYER_ONLY)`
- **ctor** `get(context)`
- **ctor** `getModel(marker)`
- **ctor** `newHolder()`
- **ctor** `setSpawnMarker(marker)`
- **method** `new SpawnMarkerEntity()`
- **ctor** `super("add", "server.commands.spawning.markers.add.desc")`
- **ctor** `translation("server.commands.errors.playerOnly")`
- **ctor** `withFlagArg("flip", "server.commands.spawning.markers.add.flip.desc")`

