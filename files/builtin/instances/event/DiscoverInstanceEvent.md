# builtin/instances/event/DiscoverInstanceEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/instances/event/DiscoverInstanceEvent.java`

## Types

### class `DiscoverInstanceEvent`

```java
abstract class DiscoverInstanceEvent extends EcsEvent /* */
```

#### Fields

- `boolean cancelled`  
  _private_
- `InstanceDiscoveryConfig discoveryConfig`  
  _final_
- `boolean display`  
  _private_
- `UUID instanceWorldUuid`  
  _final_

#### Methods / Constructors

- **method** `public DiscoverInstanceEvent(@Nonnull UUID instanceWorldUuid, @Nonnull InstanceDiscoveryConfig discoveryConfig)`
- **method** `public Display(@Nonnull UUID instanceWorldUuid, @Nonnull InstanceDiscoveryConfig discoveryConfig)`
- **method** `InstanceDiscoveryConfig getDiscoveryConfig()`  
  _public_
- **method** `UUID getInstanceWorldUuid()`  
  _public_
- **method** `boolean isCancelled()`  
  _public_
- **ctor** `isDisplay()`
- **method** `void setCancelled(boolean cancelled)`  
  _public_
- **method** `void setDisplay(boolean display)`  
  _public_
- **method** `boolean shouldDisplay()`  
  _public_
- **ctor** `super(instanceWorldUuid, discoveryConfig)`

### class `Display`

```java
static class Display extends DiscoverInstanceEvent /* */ implements ICancellableEcsEvent /* */ implements ICancellableEcsEvent /* */
```

#### Fields

- `boolean cancelled`  
  _private_
- `boolean display`  
  _private_

#### Methods / Constructors

- **method** `public Display(@Nonnull UUID instanceWorldUuid, @Nonnull InstanceDiscoveryConfig discoveryConfig)`
- **method** `boolean isCancelled()`  
  _public_
- **ctor** `isDisplay()`
- **method** `void setCancelled(boolean cancelled)`  
  _public_
- **method** `void setDisplay(boolean display)`  
  _public_
- **method** `boolean shouldDisplay()`  
  _public_
- **ctor** `super(instanceWorldUuid, discoveryConfig)`

