# server/spawning/commands/SpawnBeaconsCommand$Add.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/commands/SpawnBeaconsCommand$Add.java`

## Types

### class `Add`

```java
class Add extends AbstractPlayerCommand /* */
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

