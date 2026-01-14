# server/core/modules/entity/hitboxcollision/HitboxCollisionSystems$Setup.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/hitboxcollision/HitboxCollisionSystems$Setup.java`

## Types

### class `Setup`

```java
public class Setup extends HolderSystem<EntityStore> /* */
```

#### Fields

- `HitboxCollision> componentType`
- `int hitboxCollisionConfigIndex`
- `Player> playerComponentType`
- `Query<EntityStore> query`  
  _final_
- `World world`

#### Methods / Constructors

- **ctor** `getHitboxCollisionConfigIndex()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getWorld()`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `public Setup(ComponentType<EntityStore, HitboxCollision> componentType, ComponentType<EntityStore, Player> playerComponentType)`

