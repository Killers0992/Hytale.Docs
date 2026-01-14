# server/core/modules/interaction/interaction/config/client/ExplodeInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/client/ExplodeInteraction.java`

## Types

### class `ExplodeInteraction`

```java
public class ExplodeInteraction extends SimpleInstantInteraction /* */
```

#### Fields

- `Archetype<EntityStore> archetype`
- `BlockChunk blockChunkComponent`
- `BlockPosition blockPosition`
- `BlockSection blockSection`
- `BlockType blockType`
- `long chunkIndex`
- `Ref<ChunkStore> chunkReference`
- `Store<ChunkStore> chunkStore`
- `BuilderCodec<ExplodeInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `ExplosionConfig config`  
  _private_
- `Damage.EnvironmentSource DAMAGE_SOURCE_EXPLOSION`  
  _final_
- `Damage.Source damageSource`
- `Vector4d hitLocation`
- `boolean isProjectile`
- `DynamicMetaStore<InteractionContext> metaStore`
- `Ref<EntityStore> ownerRef`
- `Vector3d position`
- `Ref<EntityStore> ref`
- `int rotationIndex`
- `TransformComponent transformComponent`
- `World world`
- `WorldChunk worldChunkComponent`

#### Methods / Constructors

- **ctor** `add(blockPosition.x, blockPosition.y, blockPosition.z)`
- **ctor** `build()`
- **ctor** `EnvironmentSource("explosion")`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `getArchetype(ref)`
- **ctor** `getBlockCenter(rotationIndex, position)`
- **ctor** `getBlockType(blockPosition.x, blockPosition.y, blockPosition.z)`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `getIfPresentMetaObject(Interaction.TARGET_BLOCK)`
- **ctor** `getIfPresentMetaObject(Interaction.HIT_LOCATION)`
- **ctor** `getMetaStore()`
- **ctor** `getOwningEntity()`
- **ctor** `getPosition()`
- **ctor** `getRotationIndex(blockPosition.x, blockPosition.y, blockPosition.z)`
- **ctor** `getSectionAtBlockY(blockPosition.y)`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(hitLocation != null)`
- **ctor** `indexChunkFromBlock(blockPosition.x, blockPosition.z)`
- **method** `new Vector3d(hitLocation.x, hitLocation.y, hitLocation.z)`
- **method** `new Vector3d()`

