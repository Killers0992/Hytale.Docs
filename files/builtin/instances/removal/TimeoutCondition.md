# builtin/instances/removal/TimeoutCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/instances/removal/TimeoutCondition.java`

## Types

### class `TimeoutCondition`

```java
public class TimeoutCondition implements RemovalCondition /* */
```

#### Fields

- `BuilderCodec<TimeoutCondition> CODEC`  
  _final_
- `InstanceDataResource data`
- `double timeoutSeconds`  
  _private_
- `TimeResource timeResource`
- `World world`

#### Methods / Constructors

- **ctor** `build()`
- **method** `double getTimeoutSeconds()`  
  _public_
- **ctor** `getWorld()`
- **method** `boolean shouldRemoveWorld(@Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `public TimeoutCondition(double timeoutSeconds)`
- **method** `public TimeoutCondition()`
- **ctor** `toSeconds(5L)`

