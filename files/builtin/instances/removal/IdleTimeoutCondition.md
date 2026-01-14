# builtin/instances/removal/IdleTimeoutCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/instances/removal/IdleTimeoutCondition.java`

## Types

### class `IdleTimeoutCondition`

```java
public class IdleTimeoutCondition implements RemovalCondition /* */
```

#### Fields

- `BuilderCodec<IdleTimeoutCondition> CODEC`  
  _final_
- `Store<EntityStore> entityStore`
- `return false`
- `boolean hasPlayer`
- `InstanceDataResource instanceDataResource`
- `double timeoutSeconds`  
  _private_
- `TimeResource timeResource`
- `World world`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(!hasPlayer)`
- **ctor** `setIdleTimeoutTimer(null)`
- **method** `boolean shouldRemoveWorld(@Nonnull Store<ChunkStore> store)`  
  _public_
- **ctor** `toSeconds(5L)`

