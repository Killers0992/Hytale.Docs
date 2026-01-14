# server/core/universe/world/PlayerUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/PlayerUtil.java`

## Types

### class `PlayerUtil`

```java
public class PlayerUtil
```

#### Fields

- `EntityTrackerSystems.EntityViewer entityViewerComponent`
- `EntityTrackerSystems.EntityViewer entityViewerComponent`
- `int index`
- `int index`
- `Model newModel`
- `PlayerRef> playerRefComponentType`
- `PlayerRef> playerRefComponentType`
- `PlayerSkinComponent playerSkinComponent`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `HiddenPlayersManager targetHiddenPlayersManager`
- `Ref<EntityStore> targetPlayerRef`
- `PlayerRef targetPlayerRefComponent`
- `PlayerRef targetPlayerRefComponent`
- `Ref<EntityStore> targetRef`
- `World world`
- `World world`
- `World world`
- `World world`

#### Methods / Constructors

- **ctor** `accept(targetPlayerRef, targetPlayerRefComponent, commandBuffer)`
- **ctor** `accept(targetRef, targetPlayerRefComponent, commandBuffer)`
- **method** `void broadcastMessageToPlayers(@Nullable UUID sourcePlayerUuid, @Nonnull Message message, @Nonnull Store<EntityStore> store)`  
  _static_
- **method** `void broadcastPacketToPlayers(@Nonnull ComponentAccessor<EntityStore> componentAccessor, @Nonnull Packet packet)`  
  _static_
- **method** `void broadcastPacketToPlayers(@Nonnull ComponentAccessor<EntityStore> componentAccessor, @Nonnull Packet... packets)`  
  _static_
- **method** `void broadcastPacketToPlayersNoCache(@Nonnull ComponentAccessor<EntityStore> componentAccessor, @Nonnull Packet packet)`  
  _static_
- **ctor** `for(int index = 0; index < archetypeChunk.size()`
- **ctor** `for(int index = 0; index < archetypeChunk.size()`
- **method** `void forEachPlayerThatCanSeeEntity(@Nonnull Ref<EntityStore> ref, @Nonnull TriConsumer<Ref<EntityStore>, PlayerRef, ComponentAccessor<EntityStore>> consumer, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `void forEachPlayerThatCanSeeEntity(@Nonnull Ref<EntityStore> ref, @Nonnull TriConsumer<Ref<EntityStore>, PlayerRef, ComponentAccessor<EntityStore>> consumer, @Nullable Ref<EntityStore> ignoredPlayerRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `getComponent(index, playerRefComponentType)`
- **ctor** `getComponent(index, playerRefComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getHiddenPlayersManager()`
- **ctor** `getReferenceTo(index)`
- **ctor** `getReferenceTo(index)`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `if(playerSkinComponent == null)`
- **method** `void resetPlayerModel(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `sendMessage(message)`
- **ctor** `setNetworkOutdated()`
- **ctor** `write(packet)`
- **ctor** `write(packets)`
- **ctor** `writeNoCache(packet)`

