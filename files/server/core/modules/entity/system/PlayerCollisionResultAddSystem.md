# server/core/modules/entity/system/PlayerCollisionResultAddSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/system/PlayerCollisionResultAddSystem.java`

## Types

### class `PlayerCollisionResultAddSystem`

```java
public class PlayerCollisionResultAddSystem extends HolderSystem<EntityStore> /* */
```

#### Fields

- `CollisionResult collisionResult`
- `CollisionResultComponent collisionResultComponent`
- `CollisionResultComponent> collisionResultComponentType`
- `Player playerComponent`
- `Player> playerComponentType`
- `Query<EntityStore> query`  
  _final_

#### Methods / Constructors

- **method** `new CollisionResultComponent()`
- **ctor** `configTriggerBlockProcessing(true, true, collisionResultComponent)`
- **ctor** `getCollisionResult()`
- **ctor** `getComponent(this.playerComponentType)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `public PlayerCollisionResultAddSystem(@Nonnull ComponentType<EntityStore, Player> playerComponentType, @Nonnull ComponentType<EntityStore, CollisionResultComponent> collisionResultComponentType)`
- **ctor** `resetLocationChange()`
- **ctor** `setDefaultPlayerSettings()`

