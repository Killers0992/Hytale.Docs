# builtin/adventure/npcobjectives/assets/KillSpawnBeaconObjectiveTaskAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/npcobjectives/assets/KillSpawnBeaconObjectiveTaskAsset.java`

## Types

### class `KillSpawnBeaconObjectiveTaskAsset`

```java
public class KillSpawnBeaconObjectiveTaskAsset extends KillObjectiveTaskAsset /* */
```

#### Fields

- `BuilderCodec<KillSpawnBeaconObjectiveTaskAsset> CODEC`  
  _final_
- `BuilderCodec<ObjectiveSpawnBeacon> CODEC`  
  _final_
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `Vector3d offset`  
  _protected_
- `int result`
- `return result`
- `String spawnBeaconId`  
  _protected_
- `ObjectiveSpawnBeacon[] spawnBeacons`  
  _protected_
- `ObjectiveSpawnBeacon that`
- `return true`
- `WorldLocationProvider worldLocationProvider`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `Vector3d getOffset()`  
  _public_
- **method** `String getSpawnBeaconId()`  
  _public_
- **method** `ObjectiveSpawnBeacon[] getSpawnBeacons()`  
  _public_
- **method** `WorldLocationProvider getWorldLocationProvider()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode()`
- **method** `public KillSpawnBeaconObjectiveTaskAsset(String descriptionId, TaskConditionAsset[] taskConditions, Vector3i[] mapMarkers, int count, String npcGroupId, ObjectiveSpawnBeacon[] spawnBeacons)`
- **method** `protected KillSpawnBeaconObjectiveTaskAsset()`
- **method** `boolean matchesAsset0(ObjectiveTaskAsset task)`  
  _protected_
- **ctor** `super(descriptionId, taskConditions, mapMarkers, count, npcGroupId)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **method** `String toString()`  
  _public_

### class `ObjectiveSpawnBeacon`

```java
static class ObjectiveSpawnBeacon
```

#### Fields

- `BuilderCodec<ObjectiveSpawnBeacon> CODEC`  
  _final_
- `return false`
- `return false`
- `return false`
- `Vector3d offset`  
  _protected_
- `int result`
- `return result`
- `String spawnBeaconId`  
  _protected_
- `ObjectiveSpawnBeacon that`
- `return true`
- `WorldLocationProvider worldLocationProvider`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `Vector3d getOffset()`  
  _public_
- **method** `String getSpawnBeaconId()`  
  _public_
- **method** `WorldLocationProvider getWorldLocationProvider()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode()`
- **method** `String toString()`  
  _public_

