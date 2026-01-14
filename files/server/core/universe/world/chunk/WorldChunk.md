# server/core/universe/world/chunk/WorldChunk.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/chunk/WorldChunk.java`

## Types

### class `WorldChunk`

```java
public class WorldChunk implements BlockAccessor, Component<ChunkStore>
```

#### Fields

- `int activeTimer`  
  _private_
- `Archetype<ChunkStore> archetype`
- `BlockChunk blockChunk`  
  _private_
- `BlockComponentChunk blockComponentChunk`  
  _private_
- `Store<ChunkStore> blockComponentStore`
- `Holder<ChunkStore> blockEntity`
- `int blockId`
- `BlockPhysics blockPhysics`
- `BlockSection blockSection`
- `BlockState blockState`
- `BlockState blockState`
- `BlockState blockState`
- `String blockStateType`
- `BlockType> blockTypeAssetMap`
- `String blockTypeKey`
- `String blockTypeKey1`
- `String blockTypeKey1`
- `int blockX`
- `int blockX`
- `int blockX`
- `int blockY`
- `int blockY`
- `int blockY`
- `int blockZ`
- `int blockZ`
- `int blockZ`
- `boolean changed`
- `return changed`
- `AtomicLong chunkLightTiming`  
  _final_
- `BuilderCodec<WorldChunk> CODEC`  
  _final_
- `ChunkColumn column`
- `ChunkColumn column`
- `ChunkColumn column`
- `ChunkColumn column`
- `Ref<ChunkStore> columnRef`
- `Ref<ChunkStore> columnRef`
- `Ref<ChunkStore> columnRef`
- `Store<ChunkStore> componentStore`
- `Store<ChunkStore> componentStore`
- `Store<ChunkStore> componentStore`
- `ComponentType componentType`
- `EntityChunk entityChunk`  
  _private_
- `return false`
- `BlockType finalBlockType`
- `int finalRotation`
- `ChunkFlag flag`
- `Flags<ChunkFlag> flags`  
  _final_
- `StampedLock flagsLock`  
  _final_
- `FluidSection fluidSection`
- `FluidSection fluidSection`
- `BlockBoundingBoxes> hitboxAssetMap`
- `Holder<ChunkStore> holder`
- `return holder`
- `Holder<ChunkStore> holder`
- `Holder<ChunkStore> holder`
- `Holder<ChunkStore> holder1`
- `return holder1`
- `int i`
- `int i`
- `int index`
- `int index`
- `int index`
- `int index`
- `boolean isInit`
- `boolean isSaving`  
  _private_
- `boolean isZero`
- `int KEEP_ALIVE_DEFAULT`  
  _final_
- `int keepAlive`  
  _private_
- `boolean keepLoaded`  
  _private_
- `boolean lightingUpdatesEnabled`  
  _private_
- `long lock`
- `long lock`
- `HytaleLogger LOGGER`  
  _final_
- `boolean needsSaving`  
  _private_
- `Holder<ChunkStore> newComponents`
- `short newHeight`
- `ItemContainerState newState`
- `WorldNotificationHandler notificationHandler`
- `boolean notify`
- `return null`
- `return null`
- `return null`
- `return null`
- `int oldBlock`
- `String oldBlockKey`
- `BlockType oldBlockType`
- `ItemContainerState oldContainer`
- `Holder<ChunkStore> oldEntityHolder`
- `short oldHeight`
- `Holder<ChunkStore> oldHolder`
- `Holder<ChunkStore> oldHolder`
- `Ref<ChunkStore> oldReference`
- `int oldRotation`
- `BlockState oldState`
- `BlockState oldState`
- `boolean out`
- `return out`
- `BlockParticleEvent particleType`
- `Ref<ChunkStore> reference`  
  _private_
- `Ref<ChunkStore> reference`
- `Ref<ChunkStore> reference`
- `Ref<ChunkStore> reference`
- `boolean sameChunk`
- `Ref<ChunkStore> section`
- `Ref<ChunkStore> section`
- `Ref<ChunkStore> section`
- `Ref<ChunkStore> section`
- `int settingsWithoutFiller`
- `int settingsWithoutSetFiller`
- `long stamp`
- `long stamp`
- `BlockState state`
- `BlockState stateAtFiller`
- `Store<ChunkStore> store`
- `Store<ChunkStore> store`
- `Store<ChunkStore> store`
- `Store<ChunkStore> store`
- `BlockType tempFinalBlockType`
- `TickProcedure tickProcedure`
- `boolean value`
- `return value`
- `boolean value`
- `return value`
- `return value`
- `World world`  
  _private_
- `int worldX`
- `int worldZ`

#### Methods / Constructors

- **ctor** `addEntity(holder, AddReason.SPAWN)`
- **ctor** `addEntityHolder(index, holder)`
- **method** `new AtomicLong()`
- **ctor** `breakBlock(blockX, blockY, blockZ, settingsWithoutFiller)`
- **ctor** `breakBlock(blockX, blockY, blockZ, settingsWithoutFiller)`
- **ctor** `build()`
- **ctor** `clear(store, section, x, y, z)`
- **method** `Component<ChunkStore> clone()`  
  _public_
- **ctor** `clone()`
- **method** `boolean consumeNeedsSaving()`  
  _public_
- **ctor** `copyEntity(reference)`
- **ctor** `debugAssertInTickingThread()`
- **ctor** `debugAssertInTickingThread()`
- **ctor** `debugAssertInTickingThread()`
- **ctor** `debugAssertInTickingThread()`
- **ctor** `for(int i = archetype.getMinIndex()`
- **ctor** `for(int i = 0; i < ChunkFlag.VALUES.length; i++)`
- **ctor** `forEnclosingClass()`
- **ctor** `get(i)`
- **ctor** `get(x, y, z)`
- **ctor** `getArchetype(this.reference)`
- **ctor** `getAsset(oldBlock)`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `int getBlock(int x, int y, int z)`  
  _public_
- **ctor** `getBlock(x, y, z)`
- **method** `BlockChunk getBlockChunk()`  
  _public_
- **method** `BlockComponentChunk getBlockComponentChunk()`  
  _public_
- **method** `Ref<ChunkStore> getBlockComponentEntity(int x, int y, int z)`  
  _public_
- **method** `Holder<ChunkStore> getBlockComponentHolder(int x, int y, int z)`  
  _public_
- **ctor** `getBlockEntity()`
- **ctor** `getBlockState(holder)`
- **ctor** `getBlockState(oldHolder)`
- **ctor** `getBlockState(holder)`
- **ctor** `getBlockState(oldHolder)`
- **ctor** `getBlockState(oldEntityHolder)`
- **method** `ChunkAccessor getChunkAccessor()`  
  _public_
- **method** `WorldChunk> getComponentType()`
- **method** `EntityChunk getEntityChunk()`  
  _public_
- **ctor** `getEntityHolder(index)`
- **ctor** `getEntityHolder(index)`
- **ctor** `getEntityReference(index)`
- **ctor** `getEntityReference(index)`
- **ctor** `getEntityReference(index)`
- **ctor** `getEntityReference(index)`
- **ctor** `getEntityReference(index)`
- **method** `int getFiller(int x, int y, int z)`  
  _public_
- **ctor** `getFiller(x, y, z)`
- **method** `int getFluidId(int x, int y, int z)`  
  _public_
- **ctor** `getFluidId(x, y, z)`
- **method** `byte getFluidLevel(int x, int y, int z)`  
  _public_
- **ctor** `getFluidLevel(x, y, z)`
- **ctor** `getHeight(x, z)`
- **method** `short getHeight(int x, int z)`  
  _public_
- **ctor** `getHeight(x, z)`
- **method** `short getHeight(int index)`  
  _public_
- **ctor** `getHeight(index)`
- **ctor** `getId()`
- **ctor** `getId()`
- **ctor** `getId()`
- **ctor** `getId()`
- **method** `long getIndex()`  
  _public_
- **ctor** `getIndex()`
- **method** `boolean getNeedsSaving()`  
  _public_
- **ctor** `getNotificationHandler()`
- **method** `Ref<ChunkStore> getReference()`  
  _public_
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getRotationIndex(x, y, z)`
- **method** `int getRotationIndex(int x, int y, int z)`  
  _public_
- **ctor** `getRotationIndex(x, y, z)`
- **ctor** `getSectionAtBlockY(y)`
- **ctor** `getState(x, y, z)`
- **ctor** `getState(blockX, blockY, blockZ)`
- **method** `BlockState getState(int x, int y, int z)`  
  _public_
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **method** `int getSupportValue(int x, int y, int z)`  
  _public_
- **ctor** `getTickProcedure(id)`
- **method** `int getTint(int x, int z)`  
  _public_
- **ctor** `getTint(x, z)`
- **method** `World getWorld()`  
  _public_
- **ctor** `getWorldChunkComponentType()`
- **method** `int getX()`  
  _public_
- **ctor** `getX()`
- **method** `int getZ()`  
  _public_
- **ctor** `getZ()`
- **ctor** `if(flag == ChunkFlag.TICKING)`
- **ctor** `if(value)`
- **ctor** `if(oldHeight <= y)`
- **ctor** `if(oldHeight == y && id == 0)`
- **ctor** `if(oldBlock == 0 && id != 0)`
- **method** `else if(oldBlock != 0 && id == 0)`
- **ctor** `if(blockEntity != null && filler == 0)`
- **ctor** `if(id != 0 && blockStateType != null && filler == 0)`
- **ctor** `if(blockState == null)`
- **ctor** `if(blockState instanceof ItemContainerState)`
- **ctor** `if(stateAtFiller instanceof ItemContainerState)`
- **ctor** `if(this.lightingUpdatesEnabled)`
- **ctor** `if(x1 == 0 && y1 == 0 && z1 == 0)`
- **ctor** `if(x1 == 0 && y1 == 0 && z1 == 0)`
- **ctor** `if(sameChunk)`
- **ctor** `if(section != null)`
- **ctor** `if(holder == null)`
- **ctor** `if(reference != null)`
- **ctor** `if(notify)`
- **ctor** `if(state != null)`
- **ctor** `if(oldHolder != null)`
- **ctor** `if(notify)`
- **ctor** `if(oldReference != null)`
- **ctor** `if(notify)`
- **method** `new IllegalArgumentException("START_INIT hasn't been set!")`
- **method** `new IllegalArgumentException("INIT is already set!")`
- **ctor** `indexBlockInColumn(x, y, z)`
- **ctor** `indexBlockInColumn(x, y, z)`
- **ctor** `indexBlockInColumn(x, y, z)`
- **ctor** `indexBlockInColumn(x, y, z)`
- **method** `void initFlags()`  
  _public_
- **ctor** `invalidateBlock(x, y, z)`
- **ctor** `invalidateLightAtBlock(this, x, y, z, blockType, oldHeight, newHeight)`
- **method** `boolean is(@Nonnull ChunkFlag flag)`  
  _public_
- **ctor** `is(flag)`
- **ctor** `is(flag)`
- **ctor** `is(ChunkFlag.INIT)`
- **ctor** `is(ChunkFlag.INIT)`
- **method** `boolean isLightingUpdatesEnabled()`  
  _public_
- **ctor** `isSameChunk(worldX, worldZ, blockX, blockZ)`
- **method** `boolean isSaving()`  
  _public_
- **method** `boolean isTicking(int x, int y, int z)`  
  _public_
- **ctor** `isTicking(x, y, z)`
- **ctor** `join()`
- **ctor** `join()`
- **ctor** `join()`
- **ctor** `length()`
- **ctor** `load(x, z)`
- **method** `void loadFromHolder(World world, int x, int z, @Nonnull Holder<ChunkStore> holder)`  
  _public_
- **ctor** `log("Chunk started ticking %s", this)`
- **ctor** `log("Chunk stopped ticking %s", this)`
- **ctor** `log("Failed to create BlockState: %s for BlockType: %s", blockStateType, blockTypeKey)`
- **method** `void markNeedsSaving()`  
  _public_
- **ctor** `max(this.keepAlive - pollCount, 0)`
- **ctor** `max(this.activeTimer - pollCount, 0)`
- **ctor** `newHolder()`
- **ctor** `newHolder()`
- **method** `boolean not(@Nonnull ChunkFlag flag)`  
  _public_
- **ctor** `not(flag)`
- **ctor** `not(flag)`
- **method** `int pollActiveTimer(int pollCount)`  
  _public_
- **method** `int pollKeepAlive(int pollCount)`  
  _public_
- **ctor** `readLock()`
- **ctor** `readLock()`
- **ctor** `removeEntity(reference, RemoveReason.REMOVE)`
- **ctor** `removeEntity(oldReference, RemoveReason.REMOVE)`
- **ctor** `removeEntityHolder(index)`
- **ctor** `removeEntityHolder(index)`
- **ctor** `removeEntityHolder(index)`
- **ctor** `reset(store, section, x, y, z)`
- **method** `void resetActiveTimer()`  
  _public_
- **ctor** `resetKeepAlive()`
- **method** `void resetKeepAlive()`  
  _public_
- **ctor** `sendBlockParticle(worldX + 0.5D, y + 0.5D, worldZ + 0.5D, id, BlockParticleEvent.Build)`
- **ctor** `sendBlockParticle(worldX + 0.5D, y + 0.5D, worldZ + 0.5D, oldBlock, particleType)`
- **ctor** `sendBlockParticle(worldX + 0.5D, y + 0.5D, worldZ + 0.5D, oldBlock, BlockParticleEvent.Break)`
- **ctor** `sendBlockParticle(worldX + 0.5D, y + 0.5D, worldZ + 0.5D, id, BlockParticleEvent.Build)`
- **method** `boolean setBlock(int x, int y, int z, int id, @Nonnull BlockType blockType, int rotation, int filler, int settings)`  
  _public_
- **method** `void setBlockComponentChunk(BlockComponentChunk blockComponentChunk)`  
  _public_
- **ctor** `setBlockPhysics(x, y, z, blockType)`
- **method** `void setBlockPhysics(int x, int y, int z, @Nonnull BlockType blockType)`  
  _private_
- **method** `void setFlag(@Nonnull ChunkFlag flag, boolean value)`  
  _public_
- **ctor** `setFlag(ChunkFlag.INIT, true)`
- **ctor** `setHeight(x, z, newHeight)`
- **method** `void setKeepLoaded(boolean keepLoaded)`  
  _public_
- **method** `void setLightingUpdatesEnabled(boolean enableLightUpdates)`  
  _public_
- **method** `void setReference(Ref<ChunkStore> reference)`  
  _public_
- **method** `void setSaving(boolean saving)`  
  _public_
- **ctor** `setState(x, y, z, newComponents)`
- **method** `void setState(int x, int y, int z, @Nullable BlockState state, boolean notify)`  
  _public_
- **ctor** `setState(x, y, z, holder)`
- **method** `void setState(int x, int y, int z, @Nullable Holder<ChunkStore> holder)`  
  _public_
- **method** `boolean setTicking(int x, int y, int z, boolean ticking)`  
  _public_
- **ctor** `setTicking(x, y, z, ticking)`
- **method** `boolean shouldKeepLoaded()`  
  _public_
- **method** `new StampedLock()`
- **ctor** `startsTicking()`
- **method** `void startsTicking()`  
  _private_
- **ctor** `stopsTicking()`
- **method** `void stopsTicking()`  
  _private_
- **ctor** `this(world, state)`
- **ctor** `toggle(flag)`
- **method** `boolean toggleFlag(@Nonnull ChunkFlag flag)`  
  _public_
- **method** `Holder<ChunkStore> toHolder()`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `tryOptimisticRead()`
- **ctor** `tryOptimisticRead()`
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockWrite(lock)`
- **ctor** `unlockWrite(lock)`
- **ctor** `updateFlag(flag, value)`
- **ctor** `updateFlag(flag, value)`
- **method** `void updateFlag(ChunkFlag flag, boolean value)`  
  _private_
- **ctor** `updateState(x, y, z, null, blockState)`
- **ctor** `updateState(x, y, z, state, blockState)`
- **ctor** `updateState(x, y, z, state, oldState)`
- **method** `private WorldChunk()`
- **method** `private WorldChunk(World world, Flags<ChunkFlag> flags)`
- **method** `public WorldChunk(World world, Flags<ChunkFlag> state, BlockChunk blockChunk, BlockComponentChunk blockComponentChunk, EntityChunk entityChunk)`
- **method** `new WorldChunk()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`

