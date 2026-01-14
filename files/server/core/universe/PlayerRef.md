# server/core/universe/PlayerRef.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/PlayerRef.java`

## Types

### class `PlayerRef`

```java
public class PlayerRef implements Component<EntityStore>, MetricProvider, IMessageReceiver /* */
```

#### Fields

- `ChunkTracker chunkTracker`  
  _final_
- `MovementStatesComponent component`
- `MovementManager component`
- `CameraManager component`
- `MetricsRegistry<PlayerRef> COMPONENT_METRICS_REGISTRY`  
  _final_
- `Ref<EntityStore> entity`  
  _private_
- `Ref<EntityStore> entity`
- `Ref<EntityStore> entityRef`
- `Ref<EntityStore> entityRef`
- `Ref<EntityStore> entityRef`
- `PacketHandler handler`
- `Vector3f headRotation`  
  _private_
- `HiddenPlayersManager hiddenPlayersManager`  
  _final_
- `Holder<EntityStore> holder`  
  _private_
- `int i`
- `PacketStatsRecorderImpl impl`
- `String language`  
  _private_
- `HytaleLogger LOGGER`  
  _final_
- `int MAX_REFERRAL_DATA_SIZE`
- `MetricsRegistry<PlayerRef> METRICS_REGISTRY`  
  _final_
- `return null`
- `return null`
- `return null`
- `return null`
- `PacketHandler packetHandler`  
  _final_
- `PacketHandler.PingInfo[] pingInfos`
- `PongType[] pongTypes`
- `PacketStatsRecorder recorder`
- `Store<EntityStore> store`
- `return this`
- `Transform transform`  
  _private_
- `String username`  
  _final_
- `UUID uuid`  
  _final_
- `UUID worldUuid`  
  _private_

#### Methods / Constructors

- **method** `void addedToStore(Ref<EntityStore> ref)`  
  _public_
- **ctor** `addEntity(this.holder, AddReason.LOAD)`
- **method** `Ref<EntityStore> addToStore(@Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `assertThread()`
- **ctor** `assertThread()`
- **ctor** `assign(transform)`
- **ctor** `assign(headRotation)`
- **method** `Component<EntityStore> clone()`  
  _public_
- **ctor** `forEnclosingClass()`
- **method** `ChunkTracker getChunkTracker()`  
  _public_
- **method** `T getComponent(@Nonnull ComponentType<EntityStore, T> componentType)`
- **ctor** `getComponent(componentType)`
- **ctor** `getComponent(this.entity, componentType)`
- **method** `PlayerRef> getComponentType()`
- **method** `Vector3f getHeadRotation()`  
  _public_
- **method** `HiddenPlayersManager getHiddenPlayersManager()`  
  _public_
- **method** `Holder<EntityStore> getHolder()`  
  _public_
- **method** `String getLanguage()`  
  _public_
- **method** `PacketHandler getPacketHandler()`  
  _public_
- **ctor** `getPacketStatsRecorder()`
- **ctor** `getPingInfo(pongTypes[i])`
- **ctor** `getPlayerRefComponentType()`
- **method** `Ref<EntityStore> getReference()`  
  _public_
- **ctor** `getStore()`
- **method** `Transform getTransform()`  
  _public_
- **method** `String getUsername()`  
  _public_
- **method** `UUID getUuid()`  
  _public_
- **ctor** `getUuid()`
- **method** `UUID getWorldUuid()`  
  _public_
- **method** `new HiddenPlayersManager()`
- **ctor** `if(entityRef == null)`
- **ctor** `if(this.holder != null)`
- **ctor** `if(port <= 0 || port > 65535)`
- **ctor** `if(data != null && data.length > 4096)`
- **method** `new IllegalArgumentException("Port must be between 1 and 65535")`
- **method** `new IllegalStateException("Already in world")`
- **method** `new IllegalStateException("Not in world")`
- **method** `new IllegalStateException("Player is still in the world")`
- **method** `boolean isValid()`  
  _public_
- **ctor** `join()`
- **method** `public PlayerRef(@Nonnull Holder<EntityStore> holder, @Nonnull UUID uuid, @Nonnull String username, @Nonnull String language, @Nonnull PacketHandler packetHandler, @Nonnull ChunkTracker chunkTracker)`
- **method** `void referToServer(@Nonnull String host, int port)`  
  _public_
- **ctor** `referToServer(host, port, null)`
- **method** `void referToServer(@Nonnull String host, int port, @Nullable byte[] data)`  
  _public_
- **ctor** `register("PingInfo", ref -> { PacketHandler handler = ref.getPacketHandler()`
- **ctor** `register("MovementStates", ref -> { Ref<EntityStore> entityRef = ref.getReference()`
- **ctor** `register("MovementManager", ref -> { Ref<EntityStore> entityRef = ref.getReference()`
- **ctor** `register("CameraManager", ref -> { /* */ Ref<EntityStore> entityRef = ref.getReference()`
- **ctor** `removeEntity(entity, RemoveReason.UNLOAD)`
- **method** `Holder<EntityStore> removeFromStore()`  
  _public_
- **method** `void replaceHolder(@Nonnull Holder<EntityStore> holder)`  
  _public_
- **ctor** `requireNonNull(host, "Host cannot be null")`
- **ctor** `return(this.entity != null || this.holder != null)`
- **method** `void sendMessage(@Nonnull Message message)`  
  _public_
- **method** `void setLanguage(@Nonnull String language)`  
  _public_
- **method** `MetricResults toMetricResults()`  
  _public_
- **ctor** `toMetricResults(this)`
- **method** `new Transform(0.0D, 0.0D, 0.0D, 0.0F, 0.0F, 0.0F)`
- **method** `void updatePosition(@Nonnull World world, @Nonnull Transform transform, @Nonnull Vector3f headRotation)`  
  _public_
- **ctor** `values()`
- **method** `new Vector3f(0.0F, 0.0F, 0.0F)`

