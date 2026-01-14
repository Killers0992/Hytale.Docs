# server/spawning/assets/spawnmarker/config/SpawnMarker$SpawnConfiguration.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/assets/spawnmarker/config/SpawnMarker$SpawnConfiguration.java`

## Types

### class `SpawnConfiguration`

```java
public class SpawnConfiguration implements IWeightedElement /* */
```

#### Fields

- `BuilderCodec<SpawnConfiguration> CODEC`  
  _final_
- `SpawnConfiguration[] EMPTY_ARRAY`  
  _final_
- `String flockDefinitionId`  
  _protected_
- `int flockDefinitionIndex`  
  _protected_
- `int index`
- `int index`
- `String npc`  
  _protected_
- `double realtimeRespawnTime`  
  _protected_
- `Duration spawnAfterGameTime`  
  _protected_
- `double weight`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `FlockAsset getFlockDefinition()`  
  _public_
- **method** `String getFlockDefinitionId()`  
  _public_
- **method** `int getFlockDefinitionIndex()`  
  _public_
- **ctor** `getFlockDefinitionIndex()`
- **ctor** `getIndex(this.flockDefinitionId)`
- **method** `String getNpc()`  
  _public_
- **method** `double getRealtimeRespawnTime()`  
  _public_
- **method** `Duration getSpawnAfterGameTime()`  
  _public_
- **method** `double getWeight()`  
  _public_
- **ctor** `if(this.flockDefinitionIndex == Integer.MIN_VALUE && this.flockDefinitionId != null)`
- **method** `new IllegalArgumentException("Unknown key! " + this.flockDefinitionId)`
- **method** `public SpawnConfiguration(String npc, double weight, double realtimeRespawnTime, Duration spawnAfterGameTime, String flockDefinitionId)`
- **method** `protected SpawnConfiguration()`

