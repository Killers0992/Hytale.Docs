# server/core/modules/entity/system/AudioSystems$TickMovementAudio.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/system/AudioSystems$TickMovementAudio.java`

## Types

### class `TickMovementAudio`

```java
public class TickMovementAudio extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `BlockType blockType`
- `BlockType blockType`
- `int insideBlockTypeId`
- `int lastInsideBlockTypeId`
- `MovementAudioComponent movementAudioComponent`
- `MovementStatesComponent movementStates`
- `Vector3d position`
- `PositionDataComponent positionDataComponent`
- `Ref<EntityStore> ref`
- `int soundEvent`
- `int soundEvent`
- `BlockSoundSet soundSet`
- `BlockSoundSet soundSet`
- `int soundSetId`
- `int soundSetId`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `getAsset(lastInsideBlockTypeId)`
- **ctor** `getAsset(soundSetId)`
- **ctor** `getAsset(insideBlockTypeId)`
- **ctor** `getAsset(soundSetId)`
- **ctor** `getBlockSoundSetIndex()`
- **ctor** `getBlockSoundSetIndex()`
- **ctor** `getInsideBlockTypeId()`
- **ctor** `getLastInsideBlockTypeId()`
- **ctor** `getOrDefault(BlockSoundEvent.MoveOut, 0)`
- **ctor** `getOrDefault(BlockSoundEvent.MoveIn, 0)`
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `if(lastInsideBlockTypeId != insideBlockTypeId)`
- **ctor** `if(lastInsideBlockTypeId != 0)`
- **ctor** `if(soundSetId != 0)`
- **ctor** `if(soundEvent != 0)`
- **method** `void playMoveInSound(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> store, @Nonnull MovementAudioComponent movementAudioComponent, @Nonnull Vector3d position, int insideBlockTypeId)`  
  _static_
- **ctor** `setLastInsideBlockTypeId(insideBlockTypeId)`
- **ctor** `setNextMoveInRepeat(MovementAudioComponent.NO_REPEAT)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

