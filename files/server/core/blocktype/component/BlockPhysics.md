# server/core/blocktype/component/BlockPhysics.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/blocktype/component/BlockPhysics.java`

## Types

### class `BlockPhysics`

```java
public class BlockPhysics implements Component<ChunkStore>
```

#### Fields

- `BlockPhysics blockPhysics`
- `BlockPhysics blockPhysics`
- `BlockPhysics blockPhysics`
- `BlockPhysics blockPhysics`
- `BlockPhysics blockPhysics`
- `BlockPhysics blockPhysics`
- `ByteBuf buf`
- `ByteBuf buf`
- `BuilderCodec<BlockPhysics> CODEC`  
  _final_
- `BlockPhysics decoBlocks`
- `return decoBlocks`
- `return false`
- `return false`
- `int i`
- `int IS_DECO_VALUE`  
  _final_
- `StampedLock lock`  
  _final_
- `int nonZeroCount`  
  _private_
- `int NULL_SUPPORT`  
  _final_
- `byte previousValue`
- `long stamp`
- `long stamp`
- `int SUPPORT_DATA_SIZE`  
  _final_
- `byte[] supportData`  
  _private_
- `return true`
- `byte v`
- `int VERSION`  
  _final_

#### Methods / Constructors

- **method** `new BlockPhysics()`
- **ctor** `buffer()`
- **ctor** `build()`
- **ctor** `catch(Throwable e)`
- **method** `void clear(@Nonnull Store<ChunkStore> store, @Nonnull Ref<ChunkStore> section, int x, int y, int z)`  
  _static_
- **method** `void clear(@Nonnull Holder<ChunkStore> section, int x, int y, int z)`  
  _static_
- **method** `Component<ChunkStore> clone()`  
  _public_
- **ctor** `copyOf(this.supportData, this.supportData.length)`
- **method** `void deserialize(@Nonnull byte[] bytes, ExtraInfo extraInfo)`  
  _private_
- **ctor** `for(int i = 0; i < 16384; i++)`
- **method** `int get(int index)`  
  _public_
- **method** `int get(int x, int y, int z)`  
  _public_
- **ctor** `getBlockPhysicsComponentType()`
- **ctor** `getBytesRelease(buf)`
- **method** `BlockPhysics> getComponentType()`
- **ctor** `getNibble(this.supportData, index)`
- **ctor** `if(this.supportData == null)`
- **ctor** `if(previousValue == 0)`
- **method** `else if(support == 0)`
- **ctor** `if(this.nonZeroCount <= 0)`
- **ctor** `if(this.supportData == null)`
- **ctor** `if(this.supportData != null)`
- **ctor** `if(this.supportData != null)`
- **ctor** `if(blockPhysics == null)`
- **ctor** `if(blockPhysics == null)`
- **ctor** `if(blockPhysics == null)`
- **ctor** `if(blockPhysics == null)`
- **method** `boolean isDeco(int x, int y, int z)`  
  _public_
- **method** `boolean isDeco(int index)`  
  _public_
- **method** `void markDeco(@Nonnull ComponentAccessor<ChunkStore> store, @Nonnull Ref<ChunkStore> section, int x, int y, int z)`  
  _static_
- **ctor** `readBytes(this.supportData)`
- **ctor** `readLock()`
- **ctor** `release()`
- **method** `void reset(@Nonnull Store<ChunkStore> store, @Nonnull Ref<ChunkStore> section, int x, int y, int z)`  
  _static_
- **method** `void reset(@Nonnull Holder<ChunkStore> section, int x, int y, int z)`  
  _static_
- **method** `byte[] serialize(ExtraInfo extraInfo)`  
  _private_
- **method** `boolean set(int index, int support)`  
  _public_
- **method** `boolean set(int x, int y, int z, int support)`  
  _public_
- **ctor** `setSupportValue(section, x, y, z, 0)`
- **method** `void setSupportValue(@Nonnull Store<ChunkStore> store, @Nonnull Ref<ChunkStore> section, int x, int y, int z, int value)`  
  _static_
- **method** `void setSupportValue(@Nonnull Holder<ChunkStore> section, int x, int y, int z, int value)`  
  _static_
- **ctor** `sneakyThrow(e)`
- **method** `new StampedLock()`
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `wrappedBuffer(bytes)`
- **ctor** `writeBytes(this.supportData)`
- **ctor** `writeLock()`

