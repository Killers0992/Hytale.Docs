# server/core/modules/time/TimeResource.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/time/TimeResource.java`

## Types

### class `TimeResource`

```java
public class TimeResource implements Resource<EntityStore> /* */
```

#### Fields

- `BuilderCodec<TimeResource> CODEC`  
  _final_
- `Instant now`  
  _private_
- `float timeDilationModifier`  
  _private_

#### Methods / Constructors

- **method** `void add(@Nonnull Duration duration)`  
  _public_
- **method** `void add(long time, @Nonnull TemporalUnit unit)`  
  _public_
- **ctor** `build()`
- **method** `Resource<EntityStore> clone()`  
  _public_
- **method** `Instant getNow()`  
  _public_
- **method** `TimeResource> getResourceType()`
- **method** `float getTimeDilationModifier()`  
  _public_
- **ctor** `getTimeResourceType()`
- **ctor** `plus(duration)`
- **ctor** `plus(time, unit)`
- **method** `void setNow(@Nonnull Instant now)`  
  _public_
- **method** `void setTimeDilationModifier(float timeDilationModifier)`  
  _public_
- **ctor** `this(Instant.EPOCH)`
- **method** `public TimeResource()`
- **method** `public TimeResource(@Nonnull Instant now)`
- **method** `new TimeResource(this.now)`
- **method** `String toString()`  
  _public_

