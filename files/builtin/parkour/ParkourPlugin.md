# builtin/parkour/ParkourPlugin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/parkour/ParkourPlugin.java`

## Types

### class `ParkourPlugin`

```java
public class ParkourPlugin extends JavaPlugin
```

#### Fields

- `Int2ObjectMap<UUID> checkpointUUIDMap`  
  _final_
- `Object2IntMap<UUID> currentCheckpointByPlayerMap`  
  _final_
- `EntityModule entityModule`
- `return instance`
- `ParkourPlugin instance`  
  _static_
- `int lastIndex`  
  _private_
- `ModelAsset modelAsset`
- `String PARKOUR_CHECKPOINT_MODEL_ID`  
  _final_
- `ParkourCheckpoint> parkourCheckpointComponentType`
- `Model parkourCheckpointModel`  
  _private_
- `Player> playerComponentType`
- `EntityStore>> playerSpatialComponent`
- `Object2LongMap<UUID> startTimeByPlayerMap`  
  _final_

#### Methods / Constructors

- **ctor** `createUnitScaleModel(modelAsset)`
- **method** `ParkourPlugin get()`  
  _static_
- **ctor** `get()`
- **ctor** `getAsset("Objective_Location_Marker")`
- **method** `Int2ObjectMap<UUID> getCheckpointUUIDMap()`  
  _public_
- **method** `Object2IntMap<UUID> getCurrentCheckpointByPlayerMap()`  
  _public_
- **method** `int getLastIndex()`  
  _public_
- **method** `ParkourCheckpoint> getParkourCheckpointComponentType()`
- **method** `Model getParkourCheckpointModel()`  
  _public_
- **ctor** `getPlayerComponentType()`
- **ctor** `getPlayerSpatialResourceType()`
- **method** `Object2LongMap<UUID> getStartTimeByPlayerMap()`  
  _public_
- **ctor** `if(modelAsset == null)`
- **method** `new Int2ObjectOpenHashMap()`
- **ctor** `intValue()`
- **method** `new Object2IntOpenHashMap()`
- **method** `new Object2LongOpenHashMap()`
- **method** `public ParkourPlugin(@Nonnull JavaPluginInit init)`
- **ctor** `registerComponent(ParkourCheckpoint.class, "ParkourCheckpoint", ParkourCheckpoint.CODEC)`
- **ctor** `replace(playerUuid, -1)`
- **method** `void resetPlayer(UUID playerUuid)`  
  _public_
- **method** `void setup()`  
  _protected_
- **method** `void start()`  
  _protected_
- **ctor** `super(init)`
- **method** `void updateLastIndex(int index)`  
  _public_
- **method** `void updateLastIndex()`  
  _public_

