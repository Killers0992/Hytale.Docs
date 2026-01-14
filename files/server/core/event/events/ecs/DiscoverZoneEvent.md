# server/core/event/events/ecs/DiscoverZoneEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/event/events/ecs/DiscoverZoneEvent.java`

## Types

### class `DiscoverZoneEvent`

```java
abstract class DiscoverZoneEvent extends EcsEvent /* */
```

#### Fields

- `boolean cancelled`  
  _private_
- `WorldMapTracker.ZoneDiscoveryInfo discoveryInfo`  
  _final_

#### Methods / Constructors

- **method** `public DiscoverZoneEvent(@Nonnull WorldMapTracker.ZoneDiscoveryInfo discoveryInfo)`
- **method** `public Display(@Nonnull WorldMapTracker.ZoneDiscoveryInfo discoveryInfo)`
- **method** `WorldMapTracker.ZoneDiscoveryInfo getDiscoveryInfo()`  
  _public_
- **method** `boolean isCancelled()`  
  _public_
- **method** `void setCancelled(boolean cancelled)`  
  _public_
- **ctor** `super(discoveryInfo)`

### class `Display`

```java
static class Display extends DiscoverZoneEvent /* */ implements ICancellableEcsEvent /* */ implements ICancellableEcsEvent /* */
```

#### Fields

- `boolean cancelled`  
  _private_

#### Methods / Constructors

- **method** `public Display(@Nonnull WorldMapTracker.ZoneDiscoveryInfo discoveryInfo)`
- **method** `boolean isCancelled()`  
  _public_
- **method** `void setCancelled(boolean cancelled)`  
  _public_
- **ctor** `super(discoveryInfo)`

