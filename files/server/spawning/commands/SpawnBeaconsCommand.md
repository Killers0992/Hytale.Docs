# server/spawning/commands/SpawnBeaconsCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/commands/SpawnBeaconsCommand.java`

## Types

### class `SpawnBeaconsCommand`

```java
public class SpawnBeaconsCommand extends AbstractCommandCollection
```

#### Fields

- `BeaconNPCSpawn beacon`
- `?> BEACON_SPAWN_ASSET_TYPE`
- `RequiredArg<BeaconNPCSpawn> beaconArg`  
  _final_
- `Message displayNameMessage`
- `SpawnBeacon entity`
- `Holder<EntityStore> holder`
- `FlagArg manualArg`  
  _final_
- `Message MESSAGE_COMMANDS_SPAWNING_BEACONS_TRIGGER_NO_SPOTS`  
  _final_
- `Message MESSAGE_COMMANDS_SPAWNING_BEACONS_TRIGGER_NOT_BEACON`  
  _final_
- `Model model`
- `ModelAsset modelAsset`
- `String modelName`
- `Vector3d position`
- `FloodFillPositionSelector positionSelectorComponent`
- `Vector3f rotation`
- `BeaconNPCSpawn spawn`
- `SpawnBeacon spawnBeaconComponent`
- `TransformComponent transformComponent`
- `BeaconSpawnWrapper wrapper`

#### Methods / Constructors

- **method** `public Add()`
- **ctor** `addEntity(holder, AddReason.SPAWN)`
- **method** `new AssetArgumentType("server.commands.spawning.beacons.arg.beacon.name", BeaconNPCSpawn.class, "server.commands.spawning.beacons.arg.beacon.usage")`
- **ctor** `createUnitScaleModel(modelAsset)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `new GeneralCommandException(MESSAGE_COMMANDS_SPAWNING_BEACONS_TRIGGER_NOT_BEACON)`
- **method** `new GeneralCommandException(MESSAGE_COMMANDS_SPAWNING_BEACONS_TRIGGER_NOT_BEACON)`
- **ctor** `get(context)`
- **ctor** `getAsset(modelName)`
- **ctor** `getModel()`
- **ctor** `getPosition()`
- **ctor** `getRotation()`
- **ctor** `getSpawn()`
- **ctor** `getSpawnMarkerModel()`
- **ctor** `if(modelAsset == null)`
- **ctor** `if(positionSelectorComponent == null)`
- **ctor** `if(spawnBeaconComponent == null)`
- **method** `public ManualTrigger()`
- **ctor** `newHolder()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_SPAWNING_BEACONS_TRIGGER_NO_SPOTS)`
- **ctor** `setSpawnWrapper(wrapper)`
- **method** `new SpawnBeacon()`
- **method** `public SpawnBeaconsCommand()`
- **ctor** `super("beacons", "server.commands.spawning.beacons.desc")`
- **ctor** `super("add", "server.commands.spawning.beacons.add.desc")`
- **ctor** `super("trigger", "server.commands.spawning.beacons.trigger.desc")`
- **ctor** `translation("server.commands.spawning.beacons.trigger.notBeacon")`
- **ctor** `translation("server.commands.spawning.beacons.trigger.no_spots")`
- **ctor** `withFlagArg("manual", "server.commands.spawning.beacons.add.manual.desc")`

### class `Add`

```java
static class Add extends AbstractPlayerCommand /* */
```

#### Fields

- `BeaconNPCSpawn beacon`
- `RequiredArg<BeaconNPCSpawn> beaconArg`  
  _final_
- `Message displayNameMessage`
- `SpawnBeacon entity`
- `Holder<EntityStore> holder`
- `FlagArg manualArg`  
  _final_
- `Model model`
- `ModelAsset modelAsset`
- `String modelName`
- `Vector3d position`
- `Vector3f rotation`
- `BeaconNPCSpawn spawn`
- `TransformComponent transformComponent`
- `BeaconSpawnWrapper wrapper`

#### Methods / Constructors

- **method** `public Add()`
- **ctor** `addEntity(holder, AddReason.SPAWN)`
- **ctor** `createUnitScaleModel(modelAsset)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getAsset(modelName)`
- **ctor** `getModel()`
- **ctor** `getPosition()`
- **ctor** `getRotation()`
- **ctor** `getSpawn()`
- **ctor** `getSpawnMarkerModel()`
- **ctor** `if(modelAsset == null)`
- **ctor** `newHolder()`
- **ctor** `setSpawnWrapper(wrapper)`
- **method** `new SpawnBeacon()`
- **ctor** `super("add", "server.commands.spawning.beacons.add.desc")`
- **ctor** `withFlagArg("manual", "server.commands.spawning.beacons.add.manual.desc")`

### class `ManualTrigger`

```java
static class ManualTrigger extends AbstractPlayerCommand /* */
```

#### Fields

- `Message MESSAGE_COMMANDS_SPAWNING_BEACONS_TRIGGER_NO_SPOTS`  
  _final_
- `Message MESSAGE_COMMANDS_SPAWNING_BEACONS_TRIGGER_NOT_BEACON`  
  _final_
- `FloodFillPositionSelector positionSelectorComponent`
- `SpawnBeacon spawnBeaconComponent`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `new GeneralCommandException(MESSAGE_COMMANDS_SPAWNING_BEACONS_TRIGGER_NOT_BEACON)`
- **method** `new GeneralCommandException(MESSAGE_COMMANDS_SPAWNING_BEACONS_TRIGGER_NOT_BEACON)`
- **ctor** `if(positionSelectorComponent == null)`
- **ctor** `if(spawnBeaconComponent == null)`
- **method** `public ManualTrigger()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_SPAWNING_BEACONS_TRIGGER_NO_SPOTS)`
- **ctor** `super("trigger", "server.commands.spawning.beacons.trigger.desc")`
- **ctor** `translation("server.commands.spawning.beacons.trigger.notBeacon")`
- **ctor** `translation("server.commands.spawning.beacons.trigger.no_spots")`

