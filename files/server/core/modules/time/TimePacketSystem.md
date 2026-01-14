# server/core/modules/time/TimePacketSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/time/TimePacketSystem.java`

## Types

### class `TimePacketSystem`

```java
public class TimePacketSystem extends DelayedSystem<EntityStore> /* */
```

#### Fields

- `float BROADCAST_INTERVAL`  
  _final_
- `World world`
- `WorldTimeResource worldTimeResource`
- `WorldTimeResource> worldTimeResourceType`

#### Methods / Constructors

- **ctor** `broadcastTimePacket(store)`
- **method** `void delayedTick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `getResource(this.worldTimeResourceType)`
- **ctor** `getWorld()`
- **ctor** `super(1.0F)`
- **method** `public TimePacketSystem(@Nonnull ResourceType<EntityStore, WorldTimeResource> worldTimeResourceType)`

