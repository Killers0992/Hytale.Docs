# builtin/portals/integrations/PortalRemovalCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/portals/integrations/PortalRemovalCondition.java`

## Types

### class `PortalRemovalCondition`

```java
public class PortalRemovalCondition implements RemovalCondition /* */
```

#### Fields

- `Store<ChunkStore> chunkStore`
- `Store<ChunkStore> chunkStore`
- `BuilderCodec<PortalRemovalCondition> CODEC`  
  _final_
- `Store<EntityStore> entityStore`
- `Store<EntityStore> entityStore`
- `return false`
- `InstanceDataResource instanceData`
- `InstanceDataResource instanceData`
- `InstanceDataResource instanceData`
- `double remainingSeconds`
- `double remainingSeconds`
- `TimeoutCondition timeLimitCondition`  
  _private_
- `double timeLimitSeconds`
- `Instant timeoutInstant`
- `TimeResource timeResource`
- `TimeResource timeResource`
- `return true`
- `return true`
- `WorldEmptyCondition worldEmptyCondition`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **method** `double getElapsedSeconds(World world)`  
  _public_
- **ctor** `getRemainingSeconds(world)`
- **method** `double getRemainingSeconds(World world)`  
  _public_
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **method** `double getTimeLimitSeconds()`  
  _private_
- **ctor** `getTimeoutSeconds()`
- **ctor** `getTimeoutSeconds()`
- **ctor** `getTimeoutSeconds()`
- **ctor** `getTimeoutTimer()`
- **ctor** `if(timeoutInstant == null)`
- **ctor** `max(0.0D, timeLimitSeconds - remainingSeconds)`
- **ctor** `max(0.0D, remainingSeconds)`
- **ctor** `max(0.0D, seconds)`
- **method** `public PortalRemovalCondition()`
- **method** `public PortalRemovalCondition(double timeLimitSeconds)`
- **method** `void setRemainingSeconds(World world, double seconds)`  
  _public_
- **method** `void setTimeLimitSeconds(double timeLimitSeconds)`  
  _private_
- **method** `boolean shouldRemoveWorld(@Nonnull Store<ChunkStore> store)`  
  _public_
- **ctor** `this(60.0D)`
- **method** `new TimeoutCondition(timeLimitSeconds)`
- **method** `new TimeoutCondition(timeLimitSeconds)`
- **method** `new WorldEmptyCondition(90.0D)`

