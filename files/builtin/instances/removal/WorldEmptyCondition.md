# builtin/instances/removal/WorldEmptyCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/instances/removal/WorldEmptyCondition.java`

## Types

### class `WorldEmptyCondition`

```java
public class WorldEmptyCondition implements RemovalCondition /* */
```

#### Fields

- `BuilderCodec<WorldEmptyCondition> CODEC`  
  _final_
- `InstanceDataResource data`
- `return false`
- `boolean hadPlayer`
- `boolean hasPlayer`
- `WorldEmptyCondition INSTANCE`  
  _final_
- `RemovalCondition[] REMOVE_WHEN_EMPTY`  
  _final_
- `double timeoutSeconds`  
  _private_
- `TimeResource timeResource`
- `return true`
- `World world`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `getWorld()`
- **ctor** `hadPlayer()`
- **ctor** `if(!hasPlayer && hadPlayer)`
- **ctor** `if(hasPlayer && !hadPlayer)`
- **ctor** `setHadPlayer(true)`
- **ctor** `setWorldTimeoutTimer(null)`
- **method** `boolean shouldRemoveWorld(@Nonnull Store<ChunkStore> store)`  
  _public_
- **ctor** `toSeconds(5L)`
- **method** `new WorldEmptyCondition()`
- **method** `public WorldEmptyCondition(double timeoutSeconds)`
- **method** `public WorldEmptyCondition()`

