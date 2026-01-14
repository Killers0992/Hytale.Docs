# server/core/universe/world/storage/EntityStore.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/storage/EntityStore.java`

## Types

### class `EntityStore`

```java
public class EntityStore implements WorldProvider
```

#### Fields

- `Ref<EntityStore> currentRef`
- `Ref<EntityStore>> entitiesByUuid`
- `EntityStore entityStore`
- `EntityStore entityStore`
- `CodecKey<Holder<EntityStore>> HOLDER_CODEC_KEY`  
  _final_
- `HytaleLogger LOGGER`  
  _final_
- `MetricsRegistry<EntityStore> METRICS_REGISTRY`  
  _final_
- `int networkId`
- `NetworkId networkIdComponent`
- `NetworkId networkIdComponent`
- `AtomicInteger networkIdCounter`  
  _final_
- `Int2ObjectMap<Ref<EntityStore>> networkIdToRef`  
  _final_
- `ComponentRegistry<EntityStore> REGISTRY`  
  _final_
- `SystemGroup<EntityStore> SEND_PACKET_GROUP`  
  _final_
- `Store<EntityStore> store`  
  _private_
- `UUIDComponent uuidComponent`
- `UUIDComponent uuidComponent`
- `World world`  
  _final_

#### Methods / Constructors

- **ctor** `addStore(this, resourceStorage, store -> this.store = store)`
- **method** `new AtomicInteger(1)`
- **ctor** `clear()`
- **method** `new CodecKey("EntityHolder")`
- **method** `new ComponentRegistry()`
- **method** `public EntityStore(@Nonnull World world)`
- **ctor** `forEnclosingClass()`
- **ctor** `get(uuid)`
- **ctor** `get(networkId)`
- **ctor** `getAndIncrement()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getExternalData()`
- **ctor** `getExternalData()`
- **ctor** `getId()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Ref<EntityStore> getRefFromNetworkId(int networkId)`  
  _public_
- **method** `Ref<EntityStore> getRefFromUUID(@Nonnull UUID uuid)`  
  _public_
- **method** `Store<EntityStore> getStore()`  
  _public_
- **method** `World getWorld()`  
  _public_
- **ctor** `if(currentRef != null)`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `put(networkId, ref)`
- **ctor** `putCodecSupplier(HOLDER_CODEC_KEY, REGISTRY::getEntityCodec)`
- **ctor** `registerSystemGroup()`
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **ctor** `requireNonNull(REGISTRY)`
- **method** `void shutdown()`  
  _public_
- **ctor** `shutdown()`
- **method** `void start(@Nonnull IResourceStorage resourceStorage)`  
  _public_
- **method** `int takeNextNetworkId()`  
  _public_
- **ctor** `takeNextNetworkId()`

### class `UUIDSystem`

```java
static class UUIDSystem extends RefSystem<EntityStore> /* */
```

#### Fields

- `Ref<EntityStore> currentRef`
- `HytaleLogger LOGGER`  
  _final_
- `UUIDComponent uuidComponent`
- `UUIDComponent uuidComponent`

#### Methods / Constructors

- **ctor** `forEnclosingClass()`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `if(currentRef != null)`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`

### class `NetworkIdSystem`

```java
static class NetworkIdSystem extends RefSystem<EntityStore> /* */
```

#### Fields

- `EntityStore entityStore`
- `EntityStore entityStore`
- `int networkId`
- `NetworkId networkIdComponent`
- `NetworkId networkIdComponent`

#### Methods / Constructors

- **ctor** `getComponentType()`
- **ctor** `getExternalData()`
- **ctor** `getExternalData()`
- **ctor** `getId()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `put(networkId, ref)`
- **ctor** `takeNextNetworkId()`

