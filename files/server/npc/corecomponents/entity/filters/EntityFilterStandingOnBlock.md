# server/npc/corecomponents/entity/filters/EntityFilterStandingOnBlock.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/entity/filters/EntityFilterStandingOnBlock.java`

## Types

### class `EntityFilterStandingOnBlock`

```java
public class EntityFilterStandingOnBlock extends EntityFilterBase /* */
```

#### Fields

- `BlockChunk blockChunkComponent`
- `int blockId`
- `int blockSet`  
  _final_
- `Ref<ChunkStore> chunkRef`
- `Store<ChunkStore> chunkStore`
- `int COST`  
  _final_
- `return false`
- `MotionController motionController`
- `NPCEntity> NPC_COMPONENT_TYPE`
- `Vector3d pos`
- `NPCEntity targetNpcComponent`
- `Role targetRole`
- `TransformComponent> TRANSFORM_COMPONENT_TYPE`
- `TransformComponent transformComponent`
- `World world`

#### Methods / Constructors

- **ctor** `blockInSet(this.blockSet, blockId)`
- **method** `int cost()`  
  _public_
- **method** `public EntityFilterStandingOnBlock(@Nonnull BuilderEntityFilterStandingOnBlock builder, @Nonnull BuilderSupport support)`
- **ctor** `getActiveMotionController()`
- **ctor** `getBlockSet(support)`
- **ctor** `getChunkRef()`
- **ctor** `getComponent(targetRef, NPC_COMPONENT_TYPE)`
- **ctor** `getComponent(targetRef, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getPosition()`
- **ctor** `getRole()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(targetNpcComponent != null)`
- **method** `boolean matchesEntity(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull Role role, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `standingOnBlockOfType(this.blockSet)`

