# server/core/modules/entity/player/PlayerHudManagerSystems$InitializeSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/player/PlayerHudManagerSystems$InitializeSystem.java`

## Types

### class `InitializeSystem`

```java
public class InitializeSystem extends RefSystem<EntityStore> /* */
```

#### Fields

- `HudManager hudManager`
- `PacketHandler packetHandler`
- `Player> PLAYER_COMPONENT_TYPE`
- `PlayerRef> PLAYER_REF_COMPONENT_TYPE`
- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `Query<EntityStore> QUERY`  
  _final_
- `return QUERY`

#### Methods / Constructors

- **ctor** `getComponent(ref, PLAYER_COMPONENT_TYPE)`
- **ctor** `getComponent(ref, PLAYER_REF_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getHudManager()`
- **ctor** `getPacketHandler()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `sendVisibleHudComponents(packetHandler)`

