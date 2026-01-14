# builtin/adventure/npcobjectives/assets/KillSpawnMarkerObjectiveTaskAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/npcobjectives/assets/KillSpawnMarkerObjectiveTaskAsset.java`

## Types

### class `KillSpawnMarkerObjectiveTaskAsset`

```java
public class KillSpawnMarkerObjectiveTaskAsset extends KillObjectiveTaskAsset /* */
```

#### Fields

- `BuilderCodec<KillSpawnMarkerObjectiveTaskAsset> CODEC`  
  _final_
- `return false`
- `return false`
- `return false`
- `KillSpawnMarkerObjectiveTaskAsset killSpawnMarkerObjectiveTaskAsset`
- `float radius`  
  _protected_
- `SpawnMarker spawnMarker`
- `String[] spawnMarkerIds`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `fail("SpawnMarker '" + o + "' can't be triggered manually!")`
- **ctor** `getAsset(o)`
- **method** `float getRadius()`  
  _public_
- **method** `String[] getSpawnMarkerIds()`  
  _public_
- **ctor** `if(task instanceof KillSpawnMarkerObjectiveTaskAsset)`
- **method** `public KillSpawnMarkerObjectiveTaskAsset(String descriptionId, TaskConditionAsset[] taskConditions, Vector3i[] mapMarkers, int count, String npcGroupId, String[] spawnMarkerIds, float radius)`
- **method** `protected KillSpawnMarkerObjectiveTaskAsset()`
- **method** `boolean matchesAsset0(ObjectiveTaskAsset task)`  
  _protected_
- **ctor** `return(killSpawnMarkerObjectiveTaskAsset.radius == this.radius)`
- **ctor** `super(descriptionId, taskConditions, mapMarkers, count, npcGroupId)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

