# server/npc/components/SpawnReference.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/components/SpawnReference.java`

## Types

### class `SpawnReference`

```java
abstract class SpawnReference implements Component<EntityStore> /* */
```

#### Fields

- `BuilderCodec<SpawnReference> BASE_CODEC`  
  _final_
- `float MARKER_LOST_TIMEOUT`  
  _final_
- `float markerLostTimeoutCounter`  
  _private_
- `InvalidatablePersistentRef reference`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Component<EntityStore> clone()`  
  _abstract_
- **method** `InvalidatablePersistentRef getReference()`  
  _public_
- **method** `new InvalidatablePersistentRef()`
- **method** `void refreshTimeoutCounter()`  
  _public_
- **method** `boolean tickMarkerLostTimeoutCounter(float dt)`  
  _public_

