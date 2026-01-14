# builtin/mounts/MountSystems$TrackerUpdate.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/mounts/MountSystems$TrackerUpdate.java`

## Types

### class `TrackerUpdate`

```java
public class TrackerUpdate extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `BlockMount blockMount`
- `BlockMountComponent blockMountComponent`
- `BlockType blockType`
- `EntityTrackerSystems.Visible> componentType`
- `MountedComponent mounted`
- `Ref<ChunkStore> mountedToBlock`
- `Ref<EntityStore> mountedToEntity`
- `int mountedToNetworkId`
- `MountedUpdate mountedUpdate`
- `Vector3f netOffset`
- `BlockMountPoint occupiedSeat`
- `Vector3f offset`
- `Vector3f position`
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> ref`
- `Vector3f rotationEuler`
- `ComponentUpdate update`
- `EntityTrackerSystems.Visible visible`

#### Methods / Constructors

- **method** `new ComponentUpdate()`
- **ctor** `getAttachmentOffset()`
- **ctor** `getComponent(index, this.componentType)`
- **ctor** `getComponentType()`
- **ctor** `getExpectedBlockType()`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getId()`
- **ctor** `getMountedToBlock()`
- **ctor** `getMountedToEntity()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getSeatBlockBySeatedEntity(ref)`
- **ctor** `if(mountedToEntity != null)`
- **method** `else if(mountedToBlock != null)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `queueUpdate(ref, update)`
- **ctor** `queueUpdatesFor(ref, visible.visibleTo, mounted)`
- **ctor** `queueUpdatesFor(ref, visible.newlyVisibleTo, mounted)`
- **method** `void queueUpdatesFor(@Nonnull Ref<EntityStore> ref, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo, @Nonnull MountedComponent component)`  
  _static_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `new UnsupportedOperationException("Couldn't create MountedUpdate packet for MountedComponent")`
- **method** `new Vector3f(offset.x, offset.y, offset.z)`

