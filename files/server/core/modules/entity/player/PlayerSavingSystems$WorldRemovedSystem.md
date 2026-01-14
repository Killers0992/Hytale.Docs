# server/core/modules/entity/player/PlayerSavingSystems$WorldRemovedSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/player/PlayerSavingSystems$WorldRemovedSystem.java`

## Types

### class `WorldRemovedSystem`

```java
public class WorldRemovedSystem extends StoreSystem<EntityStore> /* */
```

#### Fields

- `Player playerComponent`
- `Player> playerComponentType`
- `PlayerRef playerRefComponent`
- `Query<EntityStore> query`  
  _final_
- `PlayerRef> refComponentType`
- `World world`

#### Methods / Constructors

- **ctor** `disconnect("Stopping world!")`
- **ctor** `getComponent(index, this.playerComponentType)`
- **ctor** `getComponent(index, this.refComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getWorld()`
- **ctor** `log("Saving Players...")`
- **ctor** `log("Disconnecting Players...")`
- **method** `void onSystemAddedToStore(@Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onSystemRemovedFromStore(@Nonnull Store<EntityStore> store)`  
  _public_
- **method** `public WorldRemovedSystem(@Nonnull ComponentType<EntityStore, Player> playerComponentType)`

