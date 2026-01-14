# server/core/modules/entity/DespawnComponent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/DespawnComponent.java`

## Types

### class `DespawnComponent`

```java
public class DespawnComponent implements Component<EntityStore>
```

#### Fields

- `BuilderCodec<DespawnComponent> CODEC`  
  _final_
- `Instant timeToDespawnAt`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `public DespawnComponent()`
- **method** `public DespawnComponent(@Nullable Instant timeToDespawnAt)`
- **method** `new DespawnComponent(this.timeToDespawnAt)`
- **method** `DespawnComponent despawnInMilliseconds(@Nonnull TimeResource time, long milliseconds)`  
  _static_
- **method** `DespawnComponent despawnInSeconds(@Nonnull TimeResource time, int seconds)`  
  _static_
- **method** `DespawnComponent despawnInSeconds(@Nonnull TimeResource time, float seconds)`  
  _static_
- **method** `DespawnComponent> getComponentType()`
- **method** `Instant getDespawn()`  
  _public_
- **ctor** `getDespawnComponentType()`
- **ctor** `if(despawnComponent != null)`
- **ctor** `if(newLifetime != null)`
- **method** `void setDespawn(Instant timeToDespawnAt)`  
  _public_
- **method** `void setDespawnTo(@Nonnull Instant from, float additionalSeconds)`  
  _public_
- **ctor** `this(null)`
- **method** `void trySetDespawn(@Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull TimeResource timeResource, @Nonnull Ref<EntityStore> ref, @Nullable DespawnComponent despawnComponent, @Nullable Float newLifetime)`  
  _static_

