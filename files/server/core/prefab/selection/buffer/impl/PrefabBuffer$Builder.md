# server/core/prefab/selection/buffer/impl/PrefabBuffer$Builder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/prefab/selection/buffer/impl/PrefabBuffer$Builder.java`

## Types

### class `Builder`

```java
public class Builder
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

