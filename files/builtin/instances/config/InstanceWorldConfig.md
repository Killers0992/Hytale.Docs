# builtin/instances/config/InstanceWorldConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/instances/config/InstanceWorldConfig.java`

## Types

### class `InstanceWorldConfig`

```java
public class InstanceWorldConfig
```

#### Fields

- `BuilderCodec<InstanceWorldConfig> CODEC`  
  _final_
- `InstanceDiscoveryConfig discovery`  
  _private_
- `String ID`  
  _final_
- `boolean preventReconnection`  
  _private_
- `RemovalCondition[] removalConditions`  
  _private_
- `WorldReturnPoint returnPoint`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `InstanceWorldConfig ensureAndGet(@Nonnull WorldConfig config)`  
  _static_
- **method** `InstanceWorldConfig get(@Nonnull WorldConfig config)`  
  _static_
- **ctor** `get(InstanceWorldConfig.class)`
- **method** `InstanceDiscoveryConfig getDiscovery()`  
  _public_
- **method** `RemovalCondition[] getRemovalConditions()`  
  _public_
- **method** `WorldReturnPoint getReturnPoint()`  
  _public_
- **method** `void setDiscovery(@Nullable InstanceDiscoveryConfig discovery)`  
  _public_
- **method** `void setRemovalConditions(@Nonnull RemovalCondition... removalConditions)`  
  _public_
- **method** `void setReturnPoint(@Nullable WorldReturnPoint returnPoint)`  
  _public_
- **method** `boolean shouldPreventReconnection()`  
  _public_

