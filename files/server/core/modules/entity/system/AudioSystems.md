# server/core/modules/entity/system/AudioSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/system/AudioSystems.java`

## Types

### class `AudioSystems`

```java
public class AudioSystems
```

#### Fields

- `AudioComponent audioComponent`
- `AudioComponent> audioComponentType`
- `BlockType blockType`
- `BlockType blockType`
- `int insideBlockTypeId`
- `int lastInsideBlockTypeId`
- `MovementAudioComponent movementAudioComponent`
- `MovementStatesComponent movementStates`
- `Vector3d position`
- `PositionDataComponent positionDataComponent`
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `int soundEvent`
- `int soundEvent`
- `BlockSoundSet soundSet`
- `BlockSoundSet soundSet`
- `int soundSetId`
- `int soundSetId`
- `TransformComponent transformComponent`
- `ComponentUpdate update`
- `EntityTrackerSystems.Visible visibleComponent`
- `EntityTrackerSystems.Visible> visibleComponentType`

#### Methods / Constructors

- **method** `new ComponentUpdate()`
- **ctor** `getAsset(lastInsideBlockTypeId)`
- **ctor** `getAsset(soundSetId)`
- **ctor** `getAsset(insideBlockTypeId)`
- **ctor** `getAsset(soundSetId)`
- **ctor** `getBlockSoundSetIndex()`
- **ctor** `getBlockSoundSetIndex()`
- **ctor** `getComponent(index, this.visibleComponentType)`
- **ctor** `getComponent(index, this.audioComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getInsideBlockTypeId()`
- **ctor** `getLastInsideBlockTypeId()`
- **ctor** `getOrDefault(BlockSoundEvent.MoveOut, 0)`
- **ctor** `getOrDefault(BlockSoundEvent.MoveIn, 0)`
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getReferenceTo(index)`
- **ctor** `getSoundEventIds()`
- **ctor** `if(lastInsideBlockTypeId != insideBlockTypeId)`
- **ctor** `if(lastInsideBlockTypeId != 0)`
- **ctor** `if(soundSetId != 0)`
- **ctor** `if(soundEvent != 0)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `void playMoveInSound(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> store, @Nonnull MovementAudioComponent movementAudioComponent, @Nonnull Vector3d position, int insideBlockTypeId)`  
  _static_
- **ctor** `queueUpdate(ref, update)`
- **ctor** `queueUpdatesFor(ref, audioComponent, visibleComponent.visibleTo)`
- **ctor** `queueUpdatesFor(ref, audioComponent, visibleComponent.newlyVisibleTo)`
- **method** `void queueUpdatesFor(@Nonnull Ref<EntityStore> ref, @Nonnull AudioComponent audioComponent, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo)`  
  _static_
- **ctor** `setLastInsideBlockTypeId(insideBlockTypeId)`
- **ctor** `setNextMoveInRepeat(MovementAudioComponent.NO_REPEAT)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

### class `EntityTrackerUpdate`

```java
static class EntityTrackerUpdate extends EntityTickingSystem<EntityStore>
```

#### Fields

- `AudioComponent audioComponent`
- `AudioComponent> audioComponentType`
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> ref`
- `ComponentUpdate update`
- `EntityTrackerSystems.Visible visibleComponent`
- `EntityTrackerSystems.Visible> visibleComponentType`

#### Methods / Constructors

- **method** `new ComponentUpdate()`
- **ctor** `getComponent(index, this.visibleComponentType)`
- **ctor** `getComponent(index, this.audioComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getSoundEventIds()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `queueUpdate(ref, update)`
- **ctor** `queueUpdatesFor(ref, audioComponent, visibleComponent.visibleTo)`
- **ctor** `queueUpdatesFor(ref, audioComponent, visibleComponent.newlyVisibleTo)`
- **method** `void queueUpdatesFor(@Nonnull Ref<EntityStore> ref, @Nonnull AudioComponent audioComponent, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo)`  
  _static_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

### class `TickMovementAudio`

```java
static class TickMovementAudio extends EntityTickingSystem<EntityStore> /* */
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

