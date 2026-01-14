# server/spawning/blockstates/SpawnMarkerBlockState.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/blockstates/SpawnMarkerBlockState.java`

## Types

### class `SpawnMarkerBlockState`

```java
public class SpawnMarkerBlockState extends BlockState /* */
```

#### Fields

- `Codec<SpawnMarkerBlockState> CODEC`  
  _final_
- `BuilderCodec<Data> CODEC`  
  _final_
- `float markerLostTimeout`  
  _private_
- `Vector3i markerOffset`  
  _private_
- `String spawnMarker`  
  _private_
- `PersistentRef spawnMarkerReference`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **method** `Vector3i getMarkerOffset()`  
  _public_
- **method** `String getSpawnMarker()`  
  _public_
- **method** `PersistentRef getSpawnMarkerReference()`  
  _public_
- **method** `void refreshMarkerLostTimeout()`  
  _public_
- **method** `void setSpawnMarkerReference(PersistentRef spawnMarkerReference)`  
  _public_
- **method** `boolean tickMarkerLostTimeout(float dt)`  
  _public_

### class `Data`

```java
static class Data extends StateData /* */
```

#### Fields

- `BuilderCodec<Data> CODEC`  
  _final_
- `Vector3i markerOffset`  
  _private_
- `String spawnMarker`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Vector3i getMarkerOffset()`  
  _public_
- **method** `String getSpawnMarker()`  
  _public_

