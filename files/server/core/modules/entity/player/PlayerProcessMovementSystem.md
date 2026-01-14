# server/core/modules/entity/player/PlayerProcessMovementSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/player/PlayerProcessMovementSystem.java`

## Types

### class `PlayerProcessMovementSystem`

```java
public class PlayerProcessMovementSystem extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `Vector3i blockPosition`
- `Box boundingBox`
- `BoundingBox boundingBoxComponent`
- `BoundingBox> boundingBoxComponentType`
- `Ref<ChunkStore> chunkRef`
- `Store<ChunkStore> chunkStore`
- `CollisionResultComponent collisionResultComponent`
- `CollisionResultComponent> collisionResultComponentType`
- `Damage damage`
- `int damageToEntity`
- `return false`
- `InteractionManager interactionManagerComponent`
- `boolean pendingCollisionCheck`
- `Player playerComponent`
- `Player> playerComponentType`
- `PlayerRef playerRefComponent`
- `PlayerRef> playerRefComponentType`
- `PositionDataComponent positionDataComponent`
- `PositionDataComponent> positionDataComponentType`
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> ref`
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentType`
- `Velocity velocityComponent`
- `Velocity> velocityComponentType`
- `World world`
- `WorldChunk worldChunkComponent`

#### Methods / Constructors

- **method** `new Damage(Damage.NULL_SOURCE, DamageCause.ENVIRONMENT, damageToEntity)`
- **ctor** `executeDamage(index, archetypeChunk, commandBuffer, damage)`
- **ctor** `getBoundingBox()`
- **ctor** `getChunkRef()`
- **ctor** `getComponent(index, this.playerComponentType)`
- **ctor** `getComponent(index, this.velocityComponentType)`
- **ctor** `getComponent(index, this.collisionResultComponentType)`
- **ctor** `getComponent(index, this.playerRefComponentType)`
- **ctor** `getComponent(index, this.transformComponentType)`
- **ctor** `getComponent(index, this.boundingBoxComponentType)`
- **ctor** `getComponent(index, this.positionDataComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(pendingCollisionCheck)`
- **ctor** `if(playerComponent.executeBlockDamage && damageToEntity > 0)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `isPendingCollisionCheck()`
- **method** `public PlayerProcessMovementSystem(@Nonnull ComponentType<EntityStore, Player> playerComponentType, @Nonnull ComponentType<EntityStore, Velocity> velocityComponentType, @Nonnull ComponentType<EntityStore, CollisionResultComponent> collisionResultComponentType)`
- **ctor** `resetLocationChange()`
- **ctor** `resetVelocity(velocityComponent)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `toVector3i()`

