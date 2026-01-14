# server/core/modules/entity/repulsion/RepulsionSystems$PlayerSetup.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/repulsion/RepulsionSystems$PlayerSetup.java`

## Types

### class `PlayerSetup`

```java
public class PlayerSetup extends HolderSystem<EntityStore> /* */
```

#### Fields

- `Repulsion> componentType`
- `Query<EntityStore> query`  
  _final_
- `RepulsionConfig repulsion`
- `int repulsionConfigIndex`
- `World world`

#### Methods / Constructors

- **ctor** `getAsset(repulsionConfigIndex)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRepulsionConfigIndex()`
- **ctor** `getWorld()`
- **ctor** `if(repulsionConfigIndex == -1)`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `public PlayerSetup(ComponentType<EntityStore, Repulsion> componentType, ComponentType<EntityStore, Player> playerComponentType)`
- **ctor** `removeComponent(this.componentType)`
- **ctor** `removeComponent(this.componentType)`

