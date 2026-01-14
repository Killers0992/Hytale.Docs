# server/spawning/blockstates/SpawnMarkerBlockReference.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/blockstates/SpawnMarkerBlockReference.java`

## Types

### class `SpawnMarkerBlockReference`

```java
public class SpawnMarkerBlockReference implements Component<EntityStore> /* */
```

#### Fields

- `Vector3i blockPosition`  
  _private_
- `BuilderCodec<SpawnMarkerBlockReference> CODEC`  
  _final_
- `float originLostTimeout`  
  _private_
- `SpawnMarkerBlockReference reference`
- `return reference`

#### Methods / Constructors

- **ctor** `build()`
- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `Vector3i getBlockPosition()`  
  _public_
- **method** `SpawnMarkerBlockReference> getComponentType()`
- **ctor** `getSpawnMarkerBlockReferenceComponentType()`
- **method** `void refreshOriginLostTimeout()`  
  _public_
- **method** `public SpawnMarkerBlockReference(Vector3i blockPosition)`
- **method** `new SpawnMarkerBlockReference()`
- **method** `private SpawnMarkerBlockReference()`
- **method** `boolean tickOriginLostTimeout(float dt)`  
  _public_

