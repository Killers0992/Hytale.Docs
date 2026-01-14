# server/core/prefab/selection/buffer/impl/PrefabBuffer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/prefab/selection/buffer/impl/PrefabBuffer.java`

## Types

### class `PrefabBuffer`

```java
public class PrefabBuffer
```

#### Fields

- `Vector3i anchor`  
  _final_
- `Vector3i anchor`  
  _private_
- `Holder[] arrayOfHolder`
- `Holder[] arrayOfHolder`
- `Holder[] arrayOfHolder`
- `BlockType> assetMap`
- `BlockType> assetMap`
- `int blockBytes`
- `int blockBytes`
- `int blockBytes`
- `int blockBytes`
- `int blockBytes`
- `int blockBytes`
- `int blockBytes`
- `int blockBytes`
- `int blockBytes`
- `int blockCount`
- `< blockCount`
- `int blockCount`
- `int blockCount`
- `< blockCount`
- `int blockCount`
- `< blockCount`
- `int blockCount`
- `< blockCount`
- `int blockCount`
- `< blockCount`
- `int blockCount`
- `< blockCount`
- `int blockCount`
- `< blockCount`
- `int blockCount`
- `< blockCount`
- `int blockId`
- `int blockId`
- `int blockId`
- `int blockId`
- `int blockId`
- `return blockId`
- `int blockId`
- `int blockId`
- `int blockY`
- `int blockY`
- `int blockY`
- `boolean bool`
- `boolean bool`
- `ByteBuf buf`  
  _private_
- `ByteBuf buf`  
  _final_
- `ByteBuf buffer`
- `ByteBuf buffer`  
  _private_
- `int bytes`
- `return bytes`
- `float chance`
- `float chance`
- `float chance`
- `float chance`
- `PrefabBuffer.ChildPrefab[] childPrefabArray`
- `ChildPrefab[] childPrefabs`  
  _final_
- `List<PrefabBuffer.ChildPrefab> childPrefabs`  
  _final_
- `PrefabBufferColumn column`
- `PrefabBufferColumn column`
- `PrefabBufferColumn column`
- `PrefabBufferColumn column`
- `PrefabBufferColumn column`
- `PrefabBufferColumn column`
- `PrefabBufferColumn column`
- `PrefabBufferColumn column`
- `PrefabBufferColumn columnData`
- `int columnIndex`
- `int columnIndex`
- `int columnIndex`
- `int columnIndex`
- `int columnIndex`
- `int columnIndex`
- `int columnIndex`
- `IntOpenHashSet columnIndexes`
- `IntIterator columnIterator`
- `Int2ObjectMap<PrefabBufferColumn> columns`  
  _final_
- `Int2ObjectMap<PrefabBufferColumn> columns`  
  _final_
- `PrefabSpawnerState> componentType`
- `int cx`
- `int cx`
- `int cz`
- `int cz`
- `float DEFAULT_CHANCE`  
  _final_
- `PrefabBufferBlockEntry entry`
- `Int2ObjectMap.Entry<PrefabBufferColumn> entry`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `int filler`
- `int filler`
- `int filler`
- `int filler`
- `return filler`
- `PrefabBufferColumn firstColumn`
- `int firstColumnBlockCount`
- `int firstColumnBlockId`
- `int firstColumnBlocksRead`
- `float firstColumnChance`
- `Holder<ChunkStore> firstColumnComponents`
- `int firstColumnFiller`
- `int firstColumnRotation`
- `int firstColumnY`
- `boolean fitHeightmap`  
  _final_
- `int FLUID_IS_BYTE`  
  _final_
- `int FLUID_IS_INT`  
  _final_
- `int FLUID_IS_SHORT`  
  _final_
- `int FLUID_MASK`  
  _final_
- `int fluidBytes`
- `int fluidBytes`
- `int fluidBytes`
- `int fluidBytes`
- `int fluidBytes`
- `int fluidBytes`
- `int fluidBytes`
- `int fluidId`
- `int fluidId`
- `int fluidId`
- `int fluidId`
- `byte fluidLevel`
- `int fluidLevel`
- `byte fluidLevel`
- `byte fluidLevel`
- `int HAS_CHANCE`  
  _final_
- `int HAS_COMPONENTS`  
  _final_
- `int HAS_FILLER`  
  _final_
- `int HAS_ROTATION`  
  _final_
- `boolean hasChance`
- `Holder<ChunkStore> holder`
- `Holder<ChunkStore> holder`
- `Holder<ChunkStore> holder`
- `Holder<ChunkStore> holder`
- `Int2ObjectOpenHashMap<Holder<ChunkStore>> holderMap`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int ID_IS_BYTE`  
  _final_
- `int ID_IS_INT`  
  _final_
- `int ID_IS_SHORT`  
  _final_
- `int ID_MASK`  
  _final_
- `boolean inheritHeightCondition`  
  _final_
- `boolean inheritSeed`  
  _final_
- `int j`
- `continue label112`
- `int lastY`
- `int mask`
- `return mask`
- `int mask`
- `int mask`
- `int mask`
- `int mask`
- `int mask`
- `int mask`
- `int mask`
- `int mask`
- `int mask`
- `int mask`
- `Vector3i max`  
  _final_
- `Vector3i max`  
  _final_
- `Vector3i min`  
  _final_
- `Vector3i min`  
  _final_
- `ObjectIterator<Int2ObjectMap.Entry<PrefabBufferColumn>> objectIterator`
- `int offset`
- `int OFFSET_IS_BYTE`  
  _final_
- `int OFFSET_IS_INT`  
  _final_
- `int OFFSET_IS_SHORT`  
  _final_
- `int OFFSET_MASK`  
  _final_
- `int offsetBytes`
- `int offsetBytes`
- `int offsetBytes`
- `int offsetBytes`
- `int offsetBytes`
- `int offsetBytes`
- `int offsetBytes`
- `int offsetBytes`
- `int offsetBytes`
- `int oldFirstColumnReaderIndex`
- `int oldFirstColumnY`
- `int oldSecondColumnReaderIndex`
- `int oldSecondColumnY`
- `String path`  
  _final_
- `String path`
- `int position`
- `int position`
- `PrefabBuffer prefabBuffer`  
  _final_
- `int readerIndex`
- `int rotatedX`
- `int rotatedX`
- `int rotatedZ`
- `int rotatedZ`
- `PrefabRotation rotation`  
  _final_
- `PrefabRotation rotation`
- `int rotation`
- `int rotation`
- `short rotation`
- `int rotation`
- `return rotation`
- `PrefabBufferColumn secondColumn`
- `int secondColumnBlockCount`
- `int secondColumnBlockId`
- `int secondColumnBlocksRead`
- `float secondColumnChance`
- `Holder<ChunkStore> secondColumnComponents`
- `int secondColumnFiller`
- `int secondColumnRotation`
- `int secondColumnY`
- `PrefabBufferAccessor secondPrefab`
- `Int2ObjectMap<PrefabBufferColumn> secondPrefabColumns`
- `PrefabSpawnerState spawnerState`
- `int SUPPORT_MASK`  
  _final_
- `int SUPPORT_OFFSET`  
  _final_
- `int supportValue`
- `int supportValue`
- `int supportValue`
- `boolean test`
- `return true`
- `return true`
- `PrefabWeights weights`  
  _final_
- `PrefabWeights weights`
- `int x`  
  _final_
- `int x`
- `int x`
- `int x`
- `int x`
- `int x`
- `int y`  
  _final_
- `int y`
- `int y`
- `return y`
- `int y`
- `int y`
- `int y`
- `int z`  
  _final_
- `int z`
- `int z`
- `int z`
- `int z`
- `int z`

#### Methods / Constructors

- **ctor** `accept(x, y, z, blockId, holder, supportValue, rotation, filler, t, fluidId, fluidLevel)`
- **ctor** `accept(x, childPrefab.y, z, childPrefab.path, childPrefab.fitHeightmap, childPrefab.inheritSeed, childPrefab.inheritHeightCondition, childPrefab.weights, childPrefab.rotation, t)`
- **ctor** `accept(x, y, z, mask, blockId, chance, holder, supportValue, rotation, filler, t)`
- **ctor** `accept(x, y, z, fluidId, fluidLevel, t)`
- **method** `void addChildPrefab(int x, int y, int z, @Nonnull String path, boolean fitHeightmap, boolean inheritSeed, boolean inheritHeightCondition, @Nullable PrefabWeights weights, @Nonnull PrefabRotation rotation)`  
  _public_
- **method** `void addColumn(int x, int z, @Nonnull PrefabBufferBlockEntry[] entries, @Nullable Holder<EntityStore>[] entityHolders)`  
  _public_
- **ctor** `assign(0)`
- **ctor** `assign(0)`
- **ctor** `buffer()`
- **method** `PrefabBuffer build()`  
  _public_
- **method** `new Builder()`
- **method** `private Builder()`
- **ctor** `byteCount(blockId)`
- **ctor** `byteCount(j)`
- **ctor** `byteCount(fluidId)`
- **ctor** `checkReleased()`
- **ctor** `checkReleased()`
- **method** `void checkReleased()`  
  _private_
- **ctor** `checkReleased()`
- **ctor** `checkReleased()`
- **ctor** `checkReleased()`
- **ctor** `checkReleased()`
- **ctor** `checkReleased()`
- **ctor** `checkReleased()`
- **ctor** `checkReleased()`
- **ctor** `checkReleased()`
- **ctor** `checkReleased()`
- **ctor** `checkReleased()`
- **ctor** `checkReleased()`
- **ctor** `checkReleased()`
- **ctor** `checkReleased()`
- **ctor** `checkReleased()`
- **ctor** `checkReleased()`
- **method** `private ChildPrefab(int x, int y, int z, @Nonnull String path, boolean fitHeightmap, boolean inheritSeed, boolean inheritHeightCondition, @Nonnull PrefabWeights weights, @Nonnull PrefabRotation rotation)`
- **method** `boolean compare(@Nonnull IPrefabBuffer.BlockComparingPrefabPredicate<T> blockComparingIterator, @Nonnull T t, @Nonnull IPrefabBuffer otherPrefab)`
- **ctor** `compare(blockComparingIterator, t, otherPrefab)`
- **ctor** `copiedBuffer(this.buf)`
- **ctor** `for(int i = 0; i < blockCount; i++)`
- **ctor** `for(int i = 0; i < blockCount; i++)`
- **ctor** `for(int i = 0; i < blockCount; i++)`
- **ctor** `for(PrefabBuffer.ChildPrefab childPrefab : this.prefabBuffer.childPrefabs)`
- **ctor** `for(int i = 0; i < blockCount; i++)`
- **ctor** `for(int i = 0; i < blockCount; i++)`
- **ctor** `for(int i = 0; i < blockCount; i++)`
- **ctor** `for(int i = 0; i < blockCount; i++)`
- **ctor** `for(int i = 0; i < blockCount; i++)`
- **method** `void forEach(@Nonnull IPrefabBuffer.ColumnPredicate<T> columnPredicate, @Nonnull IPrefabBuffer.BlockConsumer<T> blockConsumer, @Nullable IPrefabBuffer.EntityConsumer<T> entityConsumer, @Nullable IPrefabBuffer.ChildConsumer<T> childConsumer, @Nonnull T t)`
- **ctor** `forEach(entry -> { /* */ int columnIndex = entry.getIntKey()`
- **ctor** `forEach(entry -> { /* */ int columnIndex = entry.getIntKey()`
- **method** `void forEachRaw(@Nonnull IPrefabBuffer.ColumnPredicate<T> columnPredicate, @Nonnull IPrefabBuffer.RawBlockConsumer<T> blockConsumer, @Nonnull IPrefabBuffer.FluidConsumer<T> fluidConsumer, @Nullable IPrefabBuffer.EntityConsumer<T> entityConsumer, @Nullable T t)`
- **method** `boolean forEachRaw(@Nonnull IPrefabBuffer.ColumnPredicate<T> columnPredicate, @Nonnull IPrefabBuffer.RawBlockPredicate<T> blockPredicate, @Nonnull IPrefabBuffer.FluidPredicate<T> fluidPredicate, @Nullable IPrefabBuffer.EntityPredicate<T> entityPredicate, @Nullable T t)`
- **ctor** `get(columnIndex)`
- **ctor** `get(columnIndex)`
- **ctor** `get(columnIndex)`
- **ctor** `get(columnIndex)`
- **method** `int getAnchorX()`  
  _public_
- **method** `int getAnchorX()`  
  _public_
- **ctor** `getAnchorX()`
- **method** `int getAnchorY()`  
  _public_
- **method** `int getAnchorY()`  
  _public_
- **ctor** `getAnchorY()`
- **method** `int getAnchorZ()`  
  _public_
- **method** `int getAnchorZ()`  
  _public_
- **ctor** `getAnchorZ()`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getBlockBytes(mask)`
- **method** `int getBlockBytes(int mask)`  
  _static_
- **ctor** `getBlockBytes(mask)`
- **ctor** `getBlockBytes(mask)`
- **ctor** `getBlockBytes(mask)`
- **ctor** `getBlockBytes(mask)`
- **ctor** `getBlockBytes(mask)`
- **ctor** `getBlockBytes(mask)`
- **ctor** `getBlockBytes(mask)`
- **ctor** `getBlockBytes(mask)`
- **method** `int getBlockId(int x, int y, int z)`  
  _public_
- **method** `int getBlockMask(int blockBytes, int fluidBytes, boolean chance, int offsetBytes, @Nullable Holder<ChunkStore> holder, byte supportValue, int rotation, int filler)`  
  _static_
- **ctor** `getBlockMask(blockBytes, fluidBytes, hasChance, offsetBytes, holder, entry.supportValue, entry.rotation, entry.filler)`
- **method** `PrefabBuffer.ChildPrefab[] getChildPrefabs()`  
  _public_
- **method** `int getColumnCount()`  
  _public_
- **ctor** `getComponent(componentType)`
- **ctor** `getComponentType(PrefabSpawnerState.class)`
- **ctor** `getEntityHolders()`
- **ctor** `getEntityHolders()`
- **ctor** `getEntityHolders()`
- **method** `int getFiller(int x, int y, int z)`  
  _public_
- **ctor** `getFluidBytes(mask)`
- **method** `int getFluidBytes(int mask)`  
  _static_
- **ctor** `getFluidBytes(mask)`
- **ctor** `getFluidBytes(mask)`
- **ctor** `getFluidBytes(mask)`
- **ctor** `getFluidBytes(mask)`
- **ctor** `getFluidBytes(mask)`
- **ctor** `getFluidBytes(mask)`
- **ctor** `getIntKey()`
- **method** `int getMaxX(@Nonnull PrefabRotation rotation)`  
  _public_
- **method** `int getMaxY()`  
  _public_
- **method** `int getMaxYAt(@Nonnull PrefabRotation rotation, int x, int z)`  
  _public_
- **method** `int getMaxZ(@Nonnull PrefabRotation rotation)`  
  _public_
- **method** `int getMinX(@Nonnull PrefabRotation rotation)`  
  _public_
- **method** `int getMinY()`  
  _public_
- **method** `int getMinYAt(@Nonnull PrefabRotation rotation, int x, int z)`  
  _public_
- **method** `int getMinZ(@Nonnull PrefabRotation rotation)`  
  _public_
- **ctor** `getOffsetBytes(mask)`
- **method** `int getOffsetBytes(int mask)`  
  _static_
- **ctor** `getOffsetBytes(mask)`
- **ctor** `getOffsetBytes(mask)`
- **ctor** `getOffsetBytes(mask)`
- **ctor** `getOffsetBytes(mask)`
- **ctor** `getOffsetBytes(mask)`
- **ctor** `getOffsetBytes(mask)`
- **ctor** `getOffsetBytes(mask)`
- **ctor** `getOffsetBytes(mask)`
- **method** `String getPath()`  
  _public_
- **ctor** `getPrefabPath()`
- **ctor** `getPrefabWeights()`
- **method** `PrefabRotation getRotation()`  
  _public_
- **ctor** `getRotation(rotation)`
- **method** `int getRotationIndex(int x, int y, int z)`  
  _public_
- **method** `int getSkipBytes(int mask)`  
  _static_
- **method** `int getSupportValue(int mask)`  
  _static_
- **ctor** `getSupportValue(mask)`
- **ctor** `getSupportValue(mask)`
- **ctor** `getSupportValue(mask)`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **method** `PrefabWeights getWeights()`  
  _public_
- **ctor** `getX()`
- **method** `int getX()`  
  _public_
- **ctor** `getX(x, z)`
- **ctor** `getX(x, z)`
- **ctor** `getX(cx, cz)`
- **ctor** `getX(childPrefab.x, childPrefab.z)`
- **ctor** `getX(cx, cz)`
- **ctor** `getY()`
- **method** `int getY()`  
  _public_
- **ctor** `getY()`
- **ctor** `getY()`
- **ctor** `getZ()`
- **method** `int getZ()`  
  _public_
- **ctor** `getZ(x, z)`
- **ctor** `getZ(x, z)`
- **ctor** `getZ(cx, cz)`
- **ctor** `getZ(childPrefab.x, childPrefab.z)`
- **ctor** `getZ(cx, cz)`
- **ctor** `handleBlockComponents(entry.rotation, x, y, z, holder)`
- **method** `void handleBlockComponents(int blockRotation, int x, int y, int z, @Nonnull Holder<ChunkStore> holder)`  
  _private_
- **method** `boolean hasChance(int mask)`  
  _static_
- **method** `boolean hasComponents(int mask)`  
  _static_
- **method** `boolean hasFiller(int mask)`  
  _static_
- **ctor** `hasNext()`
- **method** `boolean hasRotation(int mask)`  
  _static_
- **ctor** `if(this.buf == null)`
- **ctor** `if(filler != 0)`
- **ctor** `if(rotation != 0)`
- **ctor** `if(blockCount > 0)`
- **ctor** `if(y <= lastY)`
- **ctor** `if(j > 65535)`
- **ctor** `if(entry.rotation != 0)`
- **ctor** `if(entry.filler != 0)`
- **ctor** `if(fluidId != 0)`
- **ctor** `if(holder != null)`
- **ctor** `if(path == null)`
- **ctor** `if(columnData != null)`
- **ctor** `if(blockCount > 0)`
- **ctor** `if(blockCount > 0)`
- **ctor** `if(blockCount > 0)`
- **ctor** `if(fluidBytes != 0)`
- **ctor** `if(arrayOfHolder != null && entityConsumer != null)`
- **ctor** `if(this.prefabBuffer.childPrefabs != null && childConsumer != null)`
- **ctor** `if(blockCount > 0)`
- **ctor** `if(fluidBytes != 0)`
- **ctor** `if(entityConsumer != null)`
- **ctor** `if(blockCount > 0)`
- **ctor** `if(fluidBytes != 0)`
- **ctor** `if(otherPrefab instanceof PrefabBufferAccessor)`
- **ctor** `if(firstColumnBlockCount == 0 && secondColumnBlockCount == 0)`
- **ctor** `if(firstColumnBlocksRead < firstColumnBlockCount || secondColumnBlocksRead < secondColumnBlockCount)`
- **ctor** `if(firstColumnBlocksRead < firstColumnBlockCount)`
- **ctor** `if(secondColumnBlocksRead < secondColumnBlockCount)`
- **ctor** `if(firstColumnY == secondColumnY)`
- **ctor** `if(oldSecondColumnReaderIndex != -1)`
- **ctor** `if(oldFirstColumnReaderIndex != -1)`
- **ctor** `if(blockY == y)`
- **ctor** `if(blockY == y)`
- **ctor** `if(blockY == y)`
- **method** `new IllegalArgumentException("x is smaller than -32768. Given: " + x)`
- **method** `new IllegalArgumentException("x is larger than 32767. Given: " + x)`
- **method** `new IllegalArgumentException("z is smaller than -32768. Given: " + z)`
- **method** `new IllegalArgumentException("z is larger than 32767. Given: " + z)`
- **method** `new IllegalArgumentException("Y Values are not sequential. " + lastY + " -> " + y)`
- **method** `new IllegalArgumentException("Offset is larger than 65535. Given: " + j)`
- **method** `new IllegalStateException("PrefabBuffer has already been released!")`
- **method** `new IllegalStateException("Column is already set! Given: " + x + ", " + z)`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `boolean isFitHeightmap()`  
  _public_
- **method** `boolean isInheritHeightCondition()`  
  _public_
- **method** `boolean isInheritSeed()`  
  _public_
- **ctor** `iterator()`
- **ctor** `iterator()`
- **method** `PrefabBufferAccessor newAccess()`  
  _public_
- **method** `PrefabBufferBlockEntry newBlockEntry(int y)`  
  _public_
- **method** `Builder newBuilder()`  
  _static_
- **ctor** `next()`
- **ctor** `nextInt()`
- **method** `new ObjectArrayList(0)`
- **ctor** `packInt(rotatedX, rotatedZ)`
- **ctor** `packInt(rotatedX, rotatedZ)`
- **method** `private PrefabBuffer(@Nonnull ByteBuf buf, @Nonnull Vector3i anchor, @Nonnull Vector3i min, @Nonnull Vector3i max, @Nonnull Int2ObjectMap<PrefabBufferColumn> columns, @Nonnull ChildPrefab[] childPrefabs)`
- **method** `new PrefabBuffer(buffer, this.anchor, this.min, this.max, this.columns, childPrefabArray)`
- **method** `new PrefabBufferAccessor(this)`
- **method** `private PrefabBufferAccessor(@Nonnull PrefabBuffer prefabBuffer)`
- **method** `new PrefabBufferBlockEntry(y)`
- **ctor** `put(y, holder)`
- **ctor** `put(columnIndex, column)`
- **ctor** `readByte()`
- **ctor** `readByte()`
- **ctor** `readByte()`
- **ctor** `readerIndex()`
- **ctor** `readerIndex(position)`
- **ctor** `readerIndex()`
- **ctor** `readerIndex(position)`
- **ctor** `readerIndex()`
- **ctor** `readerIndex(position)`
- **ctor** `readerIndex()`
- **ctor** `readerIndex(position)`
- **ctor** `readerIndex(oldSecondColumnReaderIndex)`
- **ctor** `readerIndex(oldFirstColumnReaderIndex)`
- **ctor** `readFloat()`
- **ctor** `readFloat()`
- **ctor** `readFloat()`
- **ctor** `readFloat()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readNumber(this.buffer, blockBytes)`
- **ctor** `readNumber(this.buffer, offsetBytes)`
- **ctor** `readNumber(this.buffer, fluidBytes - 1)`
- **ctor** `readNumber(this.buffer, blockBytes)`
- **ctor** `readNumber(this.buffer, offsetBytes)`
- **ctor** `readNumber(this.buffer, fluidBytes - 1)`
- **ctor** `readNumber(this.buffer, blockBytes)`
- **ctor** `readNumber(this.buffer, offsetBytes)`
- **ctor** `readNumber(this.buffer, fluidBytes - 1)`
- **ctor** `readNumber(this.buffer, blockBytes)`
- **ctor** `readNumber(this.buffer, offsetBytes)`
- **ctor** `readNumber(secondPrefab.buffer, blockBytes)`
- **ctor** `readNumber(secondPrefab.buffer, offsetBytes)`
- **ctor** `readNumber(this.buffer, blockBytes)`
- **ctor** `readNumber(this.buffer, offsetBytes)`
- **ctor** `readNumber(this.buffer, blockBytes)`
- **ctor** `readNumber(this.buffer, offsetBytes)`
- **ctor** `readNumber(this.buffer, blockBytes)`
- **ctor** `readNumber(this.buffer, offsetBytes)`
- **ctor** `readUnsignedByte()`
- **ctor** `readUnsignedByte()`
- **ctor** `readUnsignedByte()`
- **ctor** `readUnsignedByte()`
- **ctor** `readUnsignedByte()`
- **ctor** `readUnsignedShort()`
- **ctor** `readUnsignedShort()`
- **ctor** `readUnsignedShort()`
- **ctor** `readUnsignedShort()`
- **ctor** `readUnsignedShort()`
- **ctor** `readUnsignedShort()`
- **ctor** `readUnsignedShort()`
- **ctor** `readUnsignedShort()`
- **ctor** `readUnsignedShort()`
- **ctor** `readUnsignedShort()`
- **ctor** `readUnsignedShort()`
- **ctor** `readUnsignedShort()`
- **ctor** `readUnsignedShort()`
- **method** `void release()`  
  _public_
- **ctor** `release()`
- **ctor** `release()`
- **method** `void release()`  
  _public_
- **ctor** `release()`
- **ctor** `retainedDuplicate()`
- **method** `void setAnchor(@Nonnull Vector3i anchor)`  
  _public_
- **ctor** `size()`
- **ctor** `skipBytes(4)`
- **ctor** `skipBytes(1)`
- **ctor** `skipBytes(2)`
- **ctor** `skipBytes(2)`
- **ctor** `skipBytes(fluidBytes)`
- **ctor** `skipBytes(fluidBytes)`
- **ctor** `skipBytes(fluidBytes)`
- **ctor** `switch(blockBytes)`
- **ctor** `switch(offsetBytes)`
- **ctor** `switch(fluidBytes)`
- **ctor** `switch(mask & 0x3)`
- **ctor** `switch(mask & 0x18)`
- **ctor** `switch(mask & 0xC0)`
- **ctor** `test(x, firstColumnY, z, firstColumnBlockId, firstColumnComponents, firstColumnChance, firstColumnRotation, firstColumnFiller, secondColumnBlockId, secondColumnComponents, secondColumnChance, secondColumnRotation, secondColumnFiller, t)`
- **ctor** `test(x, firstColumnY, z, firstColumnBlockId, firstColumnComponents, firstColumnChance, firstColumnRotation, firstColumnFiller, -2147483648, null, 1.0F, 0, 0, t)`
- **ctor** `test(x, secondColumnY, z, -2147483648, null, 1.0F, 0, 0, secondColumnBlockId, secondColumnComponents, secondColumnChance, secondColumnRotation, secondColumnFiller, t)`
- **ctor** `toArray(x$0 -> new PrefabBuffer.ChildPrefab[x$0])`
- **ctor** `unpackLeft(columnIndex)`
- **ctor** `unpackLeft(columnIndex)`
- **ctor** `unpackLeft(columnIndex)`
- **ctor** `unpackLeft(columnIndex)`
- **ctor** `unpackRight(columnIndex)`
- **ctor** `unpackRight(columnIndex)`
- **ctor** `unpackRight(columnIndex)`
- **ctor** `unpackRight(columnIndex)`
- **method** `new UnsupportedOperationException("Unable to access block with chance!")`
- **method** `new UnsupportedOperationException("Unable to access block with chance!")`
- **method** `new UnsupportedOperationException("Unable to access block with chance!")`
- **method** `new Vector3i(Vector3i.MAX)`
- **method** `new Vector3i(Vector3i.MIN)`
- **ctor** `while(true)`
- **ctor** `writeByte(entry.rotation)`
- **ctor** `writeByte(fluidLevel)`
- **ctor** `writeFloat(chance)`
- **ctor** `writeInt(blockCount)`
- **ctor** `writeInt(offset - 1)`
- **ctor** `writeNumber(this.buf, blockBytes, blockId)`
- **ctor** `writeNumber(this.buf, offsetBytes, j)`
- **ctor** `writeNumber(this.buf, fluidBytes, fluidId)`
- **ctor** `writerIndex()`
- **ctor** `writeShort(mask)`
- **ctor** `writeShort(entry.filler)`

### interface `BlockMaskConstants`

```java
static interface BlockMaskConstants
```

#### Fields

- `int bytes`
- `return bytes`
- `int FLUID_IS_BYTE`  
  _final_
- `int FLUID_IS_INT`  
  _final_
- `int FLUID_IS_SHORT`  
  _final_
- `int FLUID_MASK`  
  _final_
- `int HAS_CHANCE`  
  _final_
- `int HAS_COMPONENTS`  
  _final_
- `int HAS_FILLER`  
  _final_
- `int HAS_ROTATION`  
  _final_
- `int ID_IS_BYTE`  
  _final_
- `int ID_IS_INT`  
  _final_
- `int ID_IS_SHORT`  
  _final_
- `int ID_MASK`  
  _final_
- `int mask`
- `return mask`
- `int OFFSET_IS_BYTE`  
  _final_
- `int OFFSET_IS_INT`  
  _final_
- `int OFFSET_IS_SHORT`  
  _final_
- `int OFFSET_MASK`  
  _final_
- `int SUPPORT_MASK`  
  _final_
- `int SUPPORT_OFFSET`  
  _final_

#### Methods / Constructors

- **ctor** `getBlockBytes(mask)`
- **method** `int getBlockBytes(int mask)`  
  _static_
- **method** `int getBlockMask(int blockBytes, int fluidBytes, boolean chance, int offsetBytes, @Nullable Holder<ChunkStore> holder, byte supportValue, int rotation, int filler)`  
  _static_
- **ctor** `getFluidBytes(mask)`
- **method** `int getFluidBytes(int mask)`  
  _static_
- **ctor** `getOffsetBytes(mask)`
- **method** `int getOffsetBytes(int mask)`  
  _static_
- **method** `int getSkipBytes(int mask)`  
  _static_
- **method** `int getSupportValue(int mask)`  
  _static_
- **method** `boolean hasChance(int mask)`  
  _static_
- **method** `boolean hasComponents(int mask)`  
  _static_
- **method** `boolean hasFiller(int mask)`  
  _static_
- **method** `boolean hasRotation(int mask)`  
  _static_
- **ctor** `if(filler != 0)`
- **ctor** `if(rotation != 0)`
- **ctor** `switch(blockBytes)`
- **ctor** `switch(offsetBytes)`
- **ctor** `switch(fluidBytes)`
- **ctor** `switch(mask & 0x3)`
- **ctor** `switch(mask & 0x18)`
- **ctor** `switch(mask & 0xC0)`

### class `ChildPrefab`

```java
static class ChildPrefab
```

#### Fields

- `boolean fitHeightmap`  
  _final_
- `boolean inheritHeightCondition`  
  _final_
- `boolean inheritSeed`  
  _final_
- `String path`  
  _final_
- `PrefabRotation rotation`  
  _final_
- `PrefabWeights weights`  
  _final_
- `int x`  
  _final_
- `int y`  
  _final_
- `int z`  
  _final_

#### Methods / Constructors

- **method** `private ChildPrefab(int x, int y, int z, @Nonnull String path, boolean fitHeightmap, boolean inheritSeed, boolean inheritHeightCondition, @Nonnull PrefabWeights weights, @Nonnull PrefabRotation rotation)`
- **method** `String getPath()`  
  _public_
- **method** `PrefabRotation getRotation()`  
  _public_
- **method** `PrefabWeights getWeights()`  
  _public_
- **method** `int getX()`  
  _public_
- **method** `int getY()`  
  _public_
- **method** `int getZ()`  
  _public_
- **method** `boolean isFitHeightmap()`  
  _public_
- **method** `boolean isInheritHeightCondition()`  
  _public_
- **method** `boolean isInheritSeed()`  
  _public_

### class `Builder`

```java
static class Builder
```

#### Fields

- `Vector3i anchor`  
  _private_
- `int blockBytes`
- `int blockCount`
- `< blockCount`
- `int blockId`
- `ByteBuf buf`  
  _final_
- `ByteBuf buffer`
- `float chance`
- `PrefabBuffer.ChildPrefab[] childPrefabArray`
- `List<PrefabBuffer.ChildPrefab> childPrefabs`  
  _final_
- `PrefabBufferColumn column`
- `int columnIndex`
- `Int2ObjectMap<PrefabBufferColumn> columns`  
  _final_
- `PrefabSpawnerState> componentType`
- `PrefabBufferBlockEntry entry`
- `int fluidBytes`
- `int fluidId`
- `byte fluidLevel`
- `boolean hasChance`
- `Holder<ChunkStore> holder`
- `Int2ObjectOpenHashMap<Holder<ChunkStore>> holderMap`
- `int i`
- `int j`
- `int lastY`
- `int mask`
- `Vector3i max`  
  _final_
- `Vector3i min`  
  _final_
- `int offset`
- `int offsetBytes`
- `String path`
- `int readerIndex`
- `PrefabRotation rotation`
- `PrefabSpawnerState spawnerState`
- `PrefabWeights weights`
- `int y`

#### Methods / Constructors

- **method** `void addChildPrefab(int x, int y, int z, @Nonnull String path, boolean fitHeightmap, boolean inheritSeed, boolean inheritHeightCondition, @Nullable PrefabWeights weights, @Nonnull PrefabRotation rotation)`  
  _public_
- **method** `void addColumn(int x, int z, @Nonnull PrefabBufferBlockEntry[] entries, @Nullable Holder<EntityStore>[] entityHolders)`  
  _public_
- **ctor** `assign(0)`
- **ctor** `assign(0)`
- **ctor** `buffer()`
- **method** `PrefabBuffer build()`  
  _public_
- **method** `private Builder()`
- **ctor** `byteCount(blockId)`
- **ctor** `byteCount(j)`
- **ctor** `byteCount(fluidId)`
- **ctor** `copiedBuffer(this.buf)`
- **ctor** `for(int i = 0; i < blockCount; i++)`
- **ctor** `getBlockMask(blockBytes, fluidBytes, hasChance, offsetBytes, holder, entry.supportValue, entry.rotation, entry.filler)`
- **ctor** `getComponent(componentType)`
- **ctor** `getComponentType(PrefabSpawnerState.class)`
- **ctor** `getPrefabPath()`
- **ctor** `getPrefabWeights()`
- **ctor** `handleBlockComponents(entry.rotation, x, y, z, holder)`
- **method** `void handleBlockComponents(int blockRotation, int x, int y, int z, @Nonnull Holder<ChunkStore> holder)`  
  _private_
- **ctor** `if(blockCount > 0)`
- **ctor** `if(y <= lastY)`
- **ctor** `if(j > 65535)`
- **ctor** `if(entry.rotation != 0)`
- **ctor** `if(entry.filler != 0)`
- **ctor** `if(fluidId != 0)`
- **ctor** `if(holder != null)`
- **ctor** `if(path == null)`
- **method** `new IllegalArgumentException("x is smaller than -32768. Given: " + x)`
- **method** `new IllegalArgumentException("x is larger than 32767. Given: " + x)`
- **method** `new IllegalArgumentException("z is smaller than -32768. Given: " + z)`
- **method** `new IllegalArgumentException("z is larger than 32767. Given: " + z)`
- **method** `new IllegalArgumentException("Y Values are not sequential. " + lastY + " -> " + y)`
- **method** `new IllegalArgumentException("Offset is larger than 65535. Given: " + j)`
- **method** `new IllegalStateException("Column is already set! Given: " + x + ", " + z)`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `PrefabBufferBlockEntry newBlockEntry(int y)`  
  _public_
- **method** `new ObjectArrayList(0)`
- **method** `new PrefabBuffer(buffer, this.anchor, this.min, this.max, this.columns, childPrefabArray)`
- **method** `new PrefabBufferBlockEntry(y)`
- **ctor** `put(y, holder)`
- **ctor** `put(columnIndex, column)`
- **ctor** `release()`
- **method** `void setAnchor(@Nonnull Vector3i anchor)`  
  _public_
- **ctor** `toArray(x$0 -> new PrefabBuffer.ChildPrefab[x$0])`
- **method** `new Vector3i(Vector3i.MAX)`
- **method** `new Vector3i(Vector3i.MIN)`
- **ctor** `writeByte(entry.rotation)`
- **ctor** `writeByte(fluidLevel)`
- **ctor** `writeFloat(chance)`
- **ctor** `writeInt(blockCount)`
- **ctor** `writeInt(offset - 1)`
- **ctor** `writeNumber(this.buf, blockBytes, blockId)`
- **ctor** `writeNumber(this.buf, offsetBytes, j)`
- **ctor** `writeNumber(this.buf, fluidBytes, fluidId)`
- **ctor** `writerIndex()`
- **ctor** `writeShort(mask)`
- **ctor** `writeShort(entry.filler)`

### class `PrefabBufferAccessor`

```java
static class PrefabBufferAccessor implements IPrefabBuffer
```

#### Fields

- `Holder[] arrayOfHolder`
- `Holder[] arrayOfHolder`
- `Holder[] arrayOfHolder`
- `BlockType> assetMap`
- `BlockType> assetMap`
- `int blockBytes`
- `int blockBytes`
- `int blockBytes`
- `int blockBytes`
- `int blockBytes`
- `int blockBytes`
- `int blockBytes`
- `int blockBytes`
- `int blockCount`
- `int blockCount`
- `< blockCount`
- `int blockCount`
- `< blockCount`
- `int blockCount`
- `< blockCount`
- `int blockCount`
- `< blockCount`
- `int blockCount`
- `< blockCount`
- `int blockCount`
- `< blockCount`
- `int blockCount`
- `< blockCount`
- `int blockId`
- `int blockId`
- `int blockId`
- `int blockId`
- `return blockId`
- `int blockId`
- `int blockId`
- `int blockY`
- `int blockY`
- `int blockY`
- `boolean bool`
- `boolean bool`
- `ByteBuf buffer`  
  _private_
- `float chance`
- `float chance`
- `float chance`
- `PrefabBufferColumn column`
- `PrefabBufferColumn column`
- `PrefabBufferColumn column`
- `PrefabBufferColumn column`
- `PrefabBufferColumn column`
- `PrefabBufferColumn column`
- `PrefabBufferColumn column`
- `PrefabBufferColumn columnData`
- `int columnIndex`
- `int columnIndex`
- `int columnIndex`
- `int columnIndex`
- `int columnIndex`
- `int columnIndex`
- `IntOpenHashSet columnIndexes`
- `IntIterator columnIterator`
- `int cx`
- `int cx`
- `int cz`
- `int cz`
- `Int2ObjectMap.Entry<PrefabBufferColumn> entry`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `int filler`
- `int filler`
- `int filler`
- `int filler`
- `return filler`
- `PrefabBufferColumn firstColumn`
- `int firstColumnBlockCount`
- `int firstColumnBlockId`
- `int firstColumnBlocksRead`
- `float firstColumnChance`
- `Holder<ChunkStore> firstColumnComponents`
- `int firstColumnFiller`
- `int firstColumnRotation`
- `int firstColumnY`
- `int fluidBytes`
- `int fluidBytes`
- `int fluidBytes`
- `int fluidBytes`
- `int fluidBytes`
- `int fluidBytes`
- `int fluidId`
- `int fluidId`
- `int fluidId`
- `int fluidLevel`
- `byte fluidLevel`
- `byte fluidLevel`
- `Holder<ChunkStore> holder`
- `Holder<ChunkStore> holder`
- `Holder<ChunkStore> holder`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `continue label112`
- `int mask`
- `int mask`
- `int mask`
- `int mask`
- `int mask`
- `int mask`
- `int mask`
- `int mask`
- `int mask`
- `ObjectIterator<Int2ObjectMap.Entry<PrefabBufferColumn>> objectIterator`
- `int offsetBytes`
- `int offsetBytes`
- `int offsetBytes`
- `int offsetBytes`
- `int offsetBytes`
- `int offsetBytes`
- `int offsetBytes`
- `int offsetBytes`
- `int oldFirstColumnReaderIndex`
- `int oldFirstColumnY`
- `int oldSecondColumnReaderIndex`
- `int oldSecondColumnY`
- `int position`
- `int position`
- `PrefabBuffer prefabBuffer`  
  _final_
- `int rotatedX`
- `int rotatedX`
- `int rotatedZ`
- `int rotatedZ`
- `int rotation`
- `int rotation`
- `short rotation`
- `int rotation`
- `return rotation`
- `PrefabBufferColumn secondColumn`
- `int secondColumnBlockCount`
- `int secondColumnBlockId`
- `int secondColumnBlocksRead`
- `float secondColumnChance`
- `Holder<ChunkStore> secondColumnComponents`
- `int secondColumnFiller`
- `int secondColumnRotation`
- `int secondColumnY`
- `PrefabBufferAccessor secondPrefab`
- `Int2ObjectMap<PrefabBufferColumn> secondPrefabColumns`
- `int supportValue`
- `int supportValue`
- `int supportValue`
- `boolean test`
- `return true`
- `return true`
- `int x`
- `int x`
- `int x`
- `int x`
- `int x`
- `int y`
- `return y`
- `int y`
- `int y`
- `int y`
- `int z`
- `int z`
- `int z`
- `int z`
- `int z`

#### Methods / Constructors

- **ctor** `accept(x, y, z, blockId, holder, supportValue, rotation, filler, t, fluidId, fluidLevel)`
- **ctor** `accept(x, childPrefab.y, z, childPrefab.path, childPrefab.fitHeightmap, childPrefab.inheritSeed, childPrefab.inheritHeightCondition, childPrefab.weights, childPrefab.rotation, t)`
- **ctor** `accept(x, y, z, mask, blockId, chance, holder, supportValue, rotation, filler, t)`
- **ctor** `accept(x, y, z, fluidId, fluidLevel, t)`
- **ctor** `checkReleased()`
- **ctor** `checkReleased()`
- **ctor** `checkReleased()`
- **ctor** `checkReleased()`
- **ctor** `checkReleased()`
- **ctor** `checkReleased()`
- **ctor** `checkReleased()`
- **ctor** `checkReleased()`
- **ctor** `checkReleased()`
- **ctor** `checkReleased()`
- **ctor** `checkReleased()`
- **ctor** `checkReleased()`
- **ctor** `checkReleased()`
- **ctor** `checkReleased()`
- **ctor** `checkReleased()`
- **method** `boolean compare(@Nonnull IPrefabBuffer.BlockComparingPrefabPredicate<T> blockComparingIterator, @Nonnull T t, @Nonnull IPrefabBuffer otherPrefab)`
- **ctor** `compare(blockComparingIterator, t, otherPrefab)`
- **ctor** `for(int i = 0; i < blockCount; i++)`
- **ctor** `for(int i = 0; i < blockCount; i++)`
- **ctor** `for(PrefabBuffer.ChildPrefab childPrefab : this.prefabBuffer.childPrefabs)`
- **ctor** `for(int i = 0; i < blockCount; i++)`
- **ctor** `for(int i = 0; i < blockCount; i++)`
- **ctor** `for(int i = 0; i < blockCount; i++)`
- **ctor** `for(int i = 0; i < blockCount; i++)`
- **ctor** `for(int i = 0; i < blockCount; i++)`
- **method** `void forEach(@Nonnull IPrefabBuffer.ColumnPredicate<T> columnPredicate, @Nonnull IPrefabBuffer.BlockConsumer<T> blockConsumer, @Nullable IPrefabBuffer.EntityConsumer<T> entityConsumer, @Nullable IPrefabBuffer.ChildConsumer<T> childConsumer, @Nonnull T t)`
- **ctor** `forEach(entry -> { /* */ int columnIndex = entry.getIntKey()`
- **ctor** `forEach(entry -> { /* */ int columnIndex = entry.getIntKey()`
- **method** `void forEachRaw(@Nonnull IPrefabBuffer.ColumnPredicate<T> columnPredicate, @Nonnull IPrefabBuffer.RawBlockConsumer<T> blockConsumer, @Nonnull IPrefabBuffer.FluidConsumer<T> fluidConsumer, @Nullable IPrefabBuffer.EntityConsumer<T> entityConsumer, @Nullable T t)`
- **method** `boolean forEachRaw(@Nonnull IPrefabBuffer.ColumnPredicate<T> columnPredicate, @Nonnull IPrefabBuffer.RawBlockPredicate<T> blockPredicate, @Nonnull IPrefabBuffer.FluidPredicate<T> fluidPredicate, @Nullable IPrefabBuffer.EntityPredicate<T> entityPredicate, @Nullable T t)`
- **ctor** `get(columnIndex)`
- **ctor** `get(columnIndex)`
- **ctor** `get(columnIndex)`
- **ctor** `get(columnIndex)`
- **method** `int getAnchorX()`  
  _public_
- **ctor** `getAnchorX()`
- **method** `int getAnchorY()`  
  _public_
- **ctor** `getAnchorY()`
- **method** `int getAnchorZ()`  
  _public_
- **ctor** `getAnchorZ()`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getBlockBytes(mask)`
- **ctor** `getBlockBytes(mask)`
- **ctor** `getBlockBytes(mask)`
- **ctor** `getBlockBytes(mask)`
- **ctor** `getBlockBytes(mask)`
- **ctor** `getBlockBytes(mask)`
- **ctor** `getBlockBytes(mask)`
- **ctor** `getBlockBytes(mask)`
- **method** `int getBlockId(int x, int y, int z)`  
  _public_
- **method** `PrefabBuffer.ChildPrefab[] getChildPrefabs()`  
  _public_
- **method** `int getColumnCount()`  
  _public_
- **ctor** `getEntityHolders()`
- **ctor** `getEntityHolders()`
- **ctor** `getEntityHolders()`
- **method** `int getFiller(int x, int y, int z)`  
  _public_
- **ctor** `getFluidBytes(mask)`
- **ctor** `getFluidBytes(mask)`
- **ctor** `getFluidBytes(mask)`
- **ctor** `getFluidBytes(mask)`
- **ctor** `getFluidBytes(mask)`
- **ctor** `getFluidBytes(mask)`
- **ctor** `getIntKey()`
- **method** `int getMaxX(@Nonnull PrefabRotation rotation)`  
  _public_
- **method** `int getMaxY()`  
  _public_
- **method** `int getMaxYAt(@Nonnull PrefabRotation rotation, int x, int z)`  
  _public_
- **method** `int getMaxZ(@Nonnull PrefabRotation rotation)`  
  _public_
- **method** `int getMinX(@Nonnull PrefabRotation rotation)`  
  _public_
- **method** `int getMinY()`  
  _public_
- **method** `int getMinYAt(@Nonnull PrefabRotation rotation, int x, int z)`  
  _public_
- **method** `int getMinZ(@Nonnull PrefabRotation rotation)`  
  _public_
- **ctor** `getOffsetBytes(mask)`
- **ctor** `getOffsetBytes(mask)`
- **ctor** `getOffsetBytes(mask)`
- **ctor** `getOffsetBytes(mask)`
- **ctor** `getOffsetBytes(mask)`
- **ctor** `getOffsetBytes(mask)`
- **ctor** `getOffsetBytes(mask)`
- **ctor** `getOffsetBytes(mask)`
- **ctor** `getRotation(rotation)`
- **method** `int getRotationIndex(int x, int y, int z)`  
  _public_
- **ctor** `getSupportValue(mask)`
- **ctor** `getSupportValue(mask)`
- **ctor** `getSupportValue(mask)`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getX(x, z)`
- **ctor** `getX(x, z)`
- **ctor** `getX(cx, cz)`
- **ctor** `getX(childPrefab.x, childPrefab.z)`
- **ctor** `getX(cx, cz)`
- **ctor** `getY()`
- **ctor** `getY()`
- **ctor** `getZ(x, z)`
- **ctor** `getZ(x, z)`
- **ctor** `getZ(cx, cz)`
- **ctor** `getZ(childPrefab.x, childPrefab.z)`
- **ctor** `getZ(cx, cz)`
- **ctor** `hasNext()`
- **ctor** `if(columnData != null)`
- **ctor** `if(blockCount > 0)`
- **ctor** `if(blockCount > 0)`
- **ctor** `if(blockCount > 0)`
- **ctor** `if(fluidBytes != 0)`
- **ctor** `if(arrayOfHolder != null && entityConsumer != null)`
- **ctor** `if(this.prefabBuffer.childPrefabs != null && childConsumer != null)`
- **ctor** `if(blockCount > 0)`
- **ctor** `if(fluidBytes != 0)`
- **ctor** `if(entityConsumer != null)`
- **ctor** `if(blockCount > 0)`
- **ctor** `if(fluidBytes != 0)`
- **ctor** `if(otherPrefab instanceof PrefabBufferAccessor)`
- **ctor** `if(firstColumnBlockCount == 0 && secondColumnBlockCount == 0)`
- **ctor** `if(firstColumnBlocksRead < firstColumnBlockCount || secondColumnBlocksRead < secondColumnBlockCount)`
- **ctor** `if(firstColumnBlocksRead < firstColumnBlockCount)`
- **ctor** `if(secondColumnBlocksRead < secondColumnBlockCount)`
- **ctor** `if(firstColumnY == secondColumnY)`
- **ctor** `if(oldSecondColumnReaderIndex != -1)`
- **ctor** `if(oldFirstColumnReaderIndex != -1)`
- **ctor** `if(blockY == y)`
- **ctor** `if(blockY == y)`
- **ctor** `if(blockY == y)`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `next()`
- **ctor** `nextInt()`
- **ctor** `packInt(rotatedX, rotatedZ)`
- **ctor** `packInt(rotatedX, rotatedZ)`
- **method** `private PrefabBufferAccessor(@Nonnull PrefabBuffer prefabBuffer)`
- **ctor** `readByte()`
- **ctor** `readByte()`
- **ctor** `readByte()`
- **ctor** `readerIndex()`
- **ctor** `readerIndex(position)`
- **ctor** `readerIndex()`
- **ctor** `readerIndex(position)`
- **ctor** `readerIndex()`
- **ctor** `readerIndex(position)`
- **ctor** `readerIndex()`
- **ctor** `readerIndex(position)`
- **ctor** `readerIndex(oldSecondColumnReaderIndex)`
- **ctor** `readerIndex(oldFirstColumnReaderIndex)`
- **ctor** `readFloat()`
- **ctor** `readFloat()`
- **ctor** `readFloat()`
- **ctor** `readFloat()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readNumber(this.buffer, blockBytes)`
- **ctor** `readNumber(this.buffer, offsetBytes)`
- **ctor** `readNumber(this.buffer, fluidBytes - 1)`
- **ctor** `readNumber(this.buffer, blockBytes)`
- **ctor** `readNumber(this.buffer, offsetBytes)`
- **ctor** `readNumber(this.buffer, fluidBytes - 1)`
- **ctor** `readNumber(this.buffer, blockBytes)`
- **ctor** `readNumber(this.buffer, offsetBytes)`
- **ctor** `readNumber(this.buffer, fluidBytes - 1)`
- **ctor** `readNumber(this.buffer, blockBytes)`
- **ctor** `readNumber(this.buffer, offsetBytes)`
- **ctor** `readNumber(secondPrefab.buffer, blockBytes)`
- **ctor** `readNumber(secondPrefab.buffer, offsetBytes)`
- **ctor** `readNumber(this.buffer, blockBytes)`
- **ctor** `readNumber(this.buffer, offsetBytes)`
- **ctor** `readNumber(this.buffer, blockBytes)`
- **ctor** `readNumber(this.buffer, offsetBytes)`
- **ctor** `readNumber(this.buffer, blockBytes)`
- **ctor** `readNumber(this.buffer, offsetBytes)`
- **ctor** `readUnsignedByte()`
- **ctor** `readUnsignedByte()`
- **ctor** `readUnsignedByte()`
- **ctor** `readUnsignedByte()`
- **ctor** `readUnsignedByte()`
- **ctor** `readUnsignedShort()`
- **ctor** `readUnsignedShort()`
- **ctor** `readUnsignedShort()`
- **ctor** `readUnsignedShort()`
- **ctor** `readUnsignedShort()`
- **ctor** `readUnsignedShort()`
- **ctor** `readUnsignedShort()`
- **ctor** `readUnsignedShort()`
- **ctor** `readUnsignedShort()`
- **ctor** `readUnsignedShort()`
- **ctor** `readUnsignedShort()`
- **ctor** `readUnsignedShort()`
- **ctor** `readUnsignedShort()`
- **method** `void release()`  
  _public_
- **ctor** `release()`
- **ctor** `retainedDuplicate()`
- **ctor** `size()`
- **ctor** `skipBytes(4)`
- **ctor** `skipBytes(1)`
- **ctor** `skipBytes(2)`
- **ctor** `skipBytes(2)`
- **ctor** `skipBytes(fluidBytes)`
- **ctor** `skipBytes(fluidBytes)`
- **ctor** `skipBytes(fluidBytes)`
- **ctor** `test(x, firstColumnY, z, firstColumnBlockId, firstColumnComponents, firstColumnChance, firstColumnRotation, firstColumnFiller, secondColumnBlockId, secondColumnComponents, secondColumnChance, secondColumnRotation, secondColumnFiller, t)`
- **ctor** `test(x, firstColumnY, z, firstColumnBlockId, firstColumnComponents, firstColumnChance, firstColumnRotation, firstColumnFiller, -2147483648, null, 1.0F, 0, 0, t)`
- **ctor** `test(x, secondColumnY, z, -2147483648, null, 1.0F, 0, 0, secondColumnBlockId, secondColumnComponents, secondColumnChance, secondColumnRotation, secondColumnFiller, t)`
- **ctor** `unpackLeft(columnIndex)`
- **ctor** `unpackLeft(columnIndex)`
- **ctor** `unpackLeft(columnIndex)`
- **ctor** `unpackLeft(columnIndex)`
- **ctor** `unpackRight(columnIndex)`
- **ctor** `unpackRight(columnIndex)`
- **ctor** `unpackRight(columnIndex)`
- **ctor** `unpackRight(columnIndex)`
- **method** `new UnsupportedOperationException("Unable to access block with chance!")`
- **method** `new UnsupportedOperationException("Unable to access block with chance!")`
- **method** `new UnsupportedOperationException("Unable to access block with chance!")`
- **ctor** `while(true)`

