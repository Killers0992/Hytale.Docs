# server/core/universe/world/meta/BlockState.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/meta/BlockState.java`

## Types

### class `BlockState`

```java
abstract class BlockState implements Component<ChunkStore> /* */
```

#### Fields

- `Archetype<ChunkStore> archetype`
- `BuilderCodec<BlockState> BASE_CODEC`  
  _final_
- `Vector3d blockCenter`
- `BlockState blockState`
- `return blockState`
- `BlockState blockState`
- `return blockState`
- `BlockType blockType`
- `BlockType blockType`
- `WorldChunk chunk`  
  _private_
- `String CLOSE_WINDOW`  
  _final_
- `CodecMapCodec<BlockState> CODEC`  
  _final_
- `Store<ChunkStore> componentStore`
- `BlockState> componentType`
- `BlockState> componentType`
- `BlockState> componentType`
- `BlockState> componentType`
- `Component<ChunkStore>> componentType`
- `ComponentType componentType1`
- `BsonDocument document`
- `Holder<ChunkStore> holder`
- `return holder`
- `Holder<ChunkStore> holder1`
- `return holder1`
- `int i`
- `int i`
- `AtomicBoolean initialized`  
  _final_
- `HytaleLogger LOGGER`  
  _final_
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `String OPEN_WINDOW`  
  _final_
- `Vector3i position`  
  _private_
- `Vector3i position`
- `Ref<ChunkStore> reference`  
  _protected_
- `StateData state`
- `return true`
- `KeyedCodec<String> TYPE_STRUCTURE`  
  _final_

#### Methods / Constructors

- **method** `Vector3i __internal_getPosition()`  
  _public_
- **ctor** `addComponent(componentType, this)`
- **ctor** `asDocument()`
- **ctor** `asDocument()`
- **method** `new AtomicBoolean(false)`
- **ctor** `build()`
- **ctor** `catch(com.hypixel.hytale.codec.lookup.ACodecMapCodec.UnknownIdException e)`
- **ctor** `clone()`
- **method** `Component<ChunkStore> clone()`  
  _public_
- **method** `new CodecMapCodec("Type")`
- **method** `BlockState ensureState(@Nonnull WorldChunk worldChunk, int x, int y, int z)`  
  _static_
- **method** `T> findComponentType(@Nonnull Archetype<ChunkStore> archetype, @Nonnull Class<C> entityClass)`
- **ctor** `for(int i = archetype.getMinIndex()`
- **ctor** `for(int i = archetype.getMinIndex()`
- **ctor** `forEnclosingClass()`
- **ctor** `get(i)`
- **ctor** `get(i)`
- **ctor** `getArchetype(this.reference)`
- **method** `Vector3i getBlockPosition()`  
  _public_
- **method** `BlockState getBlockState(@Nullable Ref<ChunkStore> reference, @Nonnull ComponentAccessor<ChunkStore> componentAccessor)`  
  _static_
- **method** `BlockState getBlockState(int index, @Nonnull ArchetypeChunk<ChunkStore> archetypeChunk)`  
  _static_
- **method** `BlockState getBlockState(@Nonnull Holder<ChunkStore> holder)`  
  _static_
- **ctor** `getBlockType()`
- **method** `BlockType getBlockType()`  
  _public_
- **ctor** `getBlockType(this.position)`
- **ctor** `getBlockType(x, y, z)`
- **method** `int getBlockX()`  
  _public_
- **method** `int getBlockY()`  
  _public_
- **method** `int getBlockZ()`  
  _public_
- **method** `Vector3d getCenteredBlockPosition()`  
  _public_
- **method** `WorldChunk getChunk()`  
  _public_
- **ctor** `getComponent(reference, componentType)`
- **ctor** `getComponent(index, componentType)`
- **ctor** `getComponent(componentType)`
- **method** `int getIndex()`  
  _public_
- **method** `Vector3i getPosition()`  
  _public_
- **method** `Ref<ChunkStore> getReference()`  
  _public_
- **method** `int getRotationIndex()`  
  _public_
- **ctor** `getRotationIndex(this.position.x, this.position.y, this.position.z)`
- **ctor** `getState()`
- **ctor** `getStore()`
- **ctor** `getX()`
- **ctor** `getZ()`
- **ctor** `if(position != null)`
- **ctor** `if(chunk != null)`
- **ctor** `if(blockState != null)`
- **method** `new IllegalArgumentException("Tried to unlock used block state")`
- **ctor** `indexBlockInColumn(this.position.x, this.position.y, this.position.z)`
- **method** `boolean initialize(BlockType blockType)`  
  _public_
- **method** `void invalidate()`  
  _public_
- **ctor** `length()`
- **ctor** `length()`
- **method** `BlockState load(BsonDocument doc, @Nonnull WorldChunk chunk, @Nonnull Vector3i pos)`  
  _static_
- **method** `BlockState load(BsonDocument doc, @Nullable WorldChunk chunk, Vector3i pos, BlockType blockType)`  
  _static_
- **method** `void markNeedsSave()`  
  _public_
- **ctor** `markNeedsSaving()`
- **ctor** `newHolder()`
- **ctor** `newHolder()`
- **method** `new NoSuchBlockStateException(e)`
- **method** `void onUnload()`  
  _public_
- **method** `BsonDocument saveToDocument()`  
  _public_
- **ctor** `set(true)`
- **method** `void setPosition(WorldChunk chunk, @Nullable Vector3i position)`  
  _public_
- **method** `void setPosition(@Nonnull Vector3i position)`  
  _public_
- **ctor** `setPosition(chunk, pos)`
- **method** `void setReference(Ref<ChunkStore> reference)`  
  _public_
- **ctor** `setState(x, y, z, blockState)`
- **method** `Holder<ChunkStore> toHolder()`  
  _public_
- **method** `void unloadFromWorld()`  
  _public_
- **method** `void validateInitialized()`  
  _public_
- **method** `new Vector3d(0.0D, 0.0D, 0.0D)`
- **method** `new Vector3i(x, y, z)`

