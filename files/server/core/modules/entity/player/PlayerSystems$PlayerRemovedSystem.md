# server/core/modules/entity/player/PlayerSystems$PlayerRemovedSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/player/PlayerSystems$PlayerRemovedSystem.java`

## Types

### class `PlayerRemovedSystem`

```java
public class PlayerRemovedSystem extends HolderSystem<EntityStore> /* */
```

#### Fields

- `Message displayName`
- `DisplayNameComponent displayNameComponent`
- `HeadRotation headRotationComponent`
- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `TransformComponent transformComponent`
- `World world`
- `WorldConfig worldConfig`

#### Methods / Constructors

- **ctor** `getComponentType()`
- **ctor** `getDisplayName()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getWorld()`
- **ctor** `getWorldConfig()`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `setQueuePackets(false)`
- **ctor** `tryFlush()`

