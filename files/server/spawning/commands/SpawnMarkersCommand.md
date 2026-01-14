# server/spawning/commands/SpawnMarkersCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/commands/SpawnMarkersCommand.java`

## Types

### class `SpawnMarkersCommand`

```java
public class SpawnMarkersCommand extends AbstractCommandCollection /* */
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
- `?> SPAWN_MARKER_ASSET_TYPE`
- `TransformComponent spawnerTransformComponent`
- `SpawnMarkerEntity spawnMarker`
- `Ref<EntityStore> spawnMarkerRef`
- `TransformComponent transformComponent`
- `WorldConfig worldConfig`
- `WorldConfig worldConfig`

#### Methods / Constructors

- **method** `public Add()`
- **ctor** `addEntity(holder, AddReason.SPAWN)`
- **method** `new AssetArgumentType("server.commands.spawning.markers.arg.marker.name", SpawnMarker.class, "server.commands.spawning.markers.arg.marker.usage")`
- **ctor** `clone()`
- **method** `public DisableCommand()`
- **method** `public EnableCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `flipRotationOnAxis(Axis.Y)`
- **method** `new GeneralCommandException(COMMANDS_ERRORS_PLAYER_ONLY)`
- **ctor** `get(context)`
- **ctor** `getModel(marker)`
- **ctor** `getWorldConfig()`
- **ctor** `getWorldConfig()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `newHolder()`
- **ctor** `setIsSpawnMarkersEnabled(true)`
- **ctor** `setIsSpawnMarkersEnabled(false)`
- **ctor** `setSpawnMarker(marker)`
- **method** `new SpawnMarkerEntity()`
- **method** `public SpawnMarkersCommand()`
- **ctor** `super("markers", "server.commands.spawning.markers.desc")`
- **ctor** `super("enable", "server.commands.spawning.markers.enable.desc")`
- **ctor** `super("disable", "server.commands.spawning.markers.disable.desc")`
- **ctor** `super("add", "server.commands.spawning.markers.add.desc")`
- **ctor** `translation("server.commands.errors.playerOnly")`
- **ctor** `withFlagArg("flip", "server.commands.spawning.markers.add.flip.desc")`

### class `EnableCommand`

```java
static class EnableCommand extends AbstractWorldCommand /* */
```

#### Fields

- `WorldConfig worldConfig`

#### Methods / Constructors

- **method** `public EnableCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getWorldConfig()`
- **ctor** `markChanged()`
- **ctor** `setIsSpawnMarkersEnabled(true)`
- **ctor** `super("enable", "server.commands.spawning.markers.enable.desc")`

### class `DisableCommand`

```java
static class DisableCommand extends AbstractWorldCommand /* */
```

#### Fields

- `WorldConfig worldConfig`

#### Methods / Constructors

- **method** `public DisableCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getWorldConfig()`
- **ctor** `markChanged()`
- **ctor** `setIsSpawnMarkersEnabled(false)`
- **ctor** `super("disable", "server.commands.spawning.markers.disable.desc")`

### class `Add`

```java
static class Add extends AbstractPlayerCommand /* */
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

