# server/core/universe/world/storage/EntityStore$NetworkIdSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/storage/EntityStore$NetworkIdSystem.java`

## Types

### class `NetworkIdSystem`

```java
public class NetworkIdSystem extends RefSystem<EntityStore> /* */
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

