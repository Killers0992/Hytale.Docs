# server/core/universe/world/chunk/section/FluidSection.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/chunk/section/FluidSection.java`

## Types

### class `FluidSection`

```java
public class FluidSection implements Component<ChunkStore>
```

#### Fields

- `Fluid> assetMap`
- `Fluid> assetMap`
- `ByteBuf buf`
- `ByteBuf buf`
- `ByteBuf buf`
- `int byteIndex`
- `int byteIndex`
- `int byteIndex`
- `byte byteValue`
- `byte byteValue`
- `byte byteValue`
- `SoftReference<CompletableFuture<CachedPacket<SetFluids>>> cachedPacket`  
  _transient_
- `boolean changed`
- `return changed`
- `IntOpenHashSet changedPositions`  
  _private_
- `BuilderCodec<FluidSection> CODEC`  
  _final_
- `int currentId`
- `return currentId`
- `byte[] data`
- `return false`
- `return false`
- `CompletableFuture<CachedPacket<SetFluids>> future`
- `return future`
- `return future`
- `int i`
- `int LEVEL_DATA_SIZE`  
  _final_
- `byte[] levelData`  
  _private_
- `boolean loaded`  
  _private_
- `byte[] localData`
- `StampedLock lock`  
  _final_
- `int nonZeroLevels`  
  _private_
- `SetFluids packet`
- `SoftReference<CompletableFuture<CachedPacket<SetFluids>>> ref`
- `ISectionPalette.SetResult result`
- `byte result`
- `return result`
- `long stamp`
- `long stamp`
- `long stamp`
- `long stamp`
- `long stamp`
- `long stamp`
- `IntOpenHashSet swapChangedPositions`  
  _private_
- `return this`
- `IntOpenHashSet tmp`
- `return tmp`
- `return true`
- `return true`
- `PaletteTypeEnum type`
- `ISectionPalette typePalette`  
  _private_
- `byte v`
- `int value`
- `int VERSION`  
  _final_
- `int x`  
  _private_
- `int y`  
  _private_
- `int z`  
  _private_

#### Methods / Constructors

- **ctor** `add(index)`
- **ctor** `buffer()`
- **ctor** `buffer(65536)`
- **ctor** `build()`
- **ctor** `catch(Throwable e)`
- **ctor** `clear()`
- **method** `Component<ChunkStore> clone()`  
  _public_
- **ctor** `demote()`
- **method** `void deserialize(@Nonnull byte[] bytes, ExtraInfo extraInfo)`  
  _private_
- **ctor** `deserialize(Fluid.KEY_DESERIALIZER, buf, 0)`
- **ctor** `for(int i = 0; i < 16384; i++)`
- **ctor** `get(index)`
- **ctor** `get(index)`
- **ctor** `get()`
- **method** `IntOpenHashSet getAndClearChangedPositions()`  
  _public_
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getBytesRelease(buf)`
- **ctor** `getBytesRelease(buf)`
- **method** `CompletableFuture<CachedPacket<SetFluids>> getCachedPacket()`  
  _public_
- **method** `FluidSection> getComponentType()`
- **method** `Fluid getFluid(int x, int y, int z)`  
  _public_
- **method** `Fluid getFluid(int index)`  
  _public_
- **method** `int getFluidId(int x, int y, int z)`  
  _public_
- **method** `int getFluidId(int index)`  
  _public_
- **method** `byte getFluidLevel(int x, int y, int z)`  
  _public_
- **method** `byte getFluidLevel(int index)`  
  _public_
- **ctor** `getFluidSectionComponentType()`
- **method** `int getX()`  
  _public_
- **method** `int getY()`  
  _public_
- **method** `int getZ()`  
  _public_
- **ctor** `if(result == ISectionPalette.SetResult.REQUIRES_PROMOTE)`
- **ctor** `if(result != ISectionPalette.SetResult.ADDED_OR_REMOVED)`
- **ctor** `if(changed && this.loaded)`
- **ctor** `if(this.levelData == null)`
- **ctor** `if(value == 0)`
- **method** `else if(level == 0)`
- **ctor** `if(this.nonZeroLevels <= 0)`
- **ctor** `if(localData != null)`
- **ctor** `if(this.levelData == null)`
- **ctor** `if(this.levelData != null)`
- **ctor** `if(this.levelData != null)`
- **method** `new IllegalStateException("Promoted fluid section failed to correctly add the new fluid")`
- **method** `new IntOpenHashSet(0)`
- **method** `new IntOpenHashSet(0)`
- **method** `boolean isEmpty()`  
  _public_
- **method** `void load(int x, int y, int z)`  
  _public_
- **method** `void preload(int x, int y, int z)`  
  _public_
- **ctor** `promote()`
- **ctor** `readBytes(this.levelData)`
- **ctor** `readLock()`
- **ctor** `readLock()`
- **ctor** `readLock()`
- **ctor** `readLock()`
- **ctor** `release()`
- **ctor** `return(result != ISectionPalette.SetResult.UNCHANGED)`
- **method** `byte[] serialize(ExtraInfo extraInfo)`  
  _private_
- **ctor** `serialize(Fluid.KEY_SERIALIZER, buf)`
- **method** `void serializeForPacket(@Nonnull ByteBuf buf)`  
  _private_
- **ctor** `serializeForPacket(buf)`
- **ctor** `serializeForPacket(buf)`
- **ctor** `set(index, fluidId)`
- **ctor** `set(index, fluidId)`
- **method** `boolean setFluid(int x, int y, int z, @Nonnull Fluid fluid, byte level)`  
  _public_
- **method** `boolean setFluid(int x, int y, int z, int fluidId, byte level)`  
  _public_
- **method** `boolean setFluid(int index, @Nonnull Fluid fluid, byte level)`  
  _public_
- **method** `boolean setFluid(int index, int fluidId, byte level)`  
  _public_
- **ctor** `setFluidLevel(index, level)`
- **method** `boolean setFluidLevel(int x, int y, int z, byte level)`  
  _private_
- **method** `boolean setFluidLevel(int index, byte level)`  
  _private_
- **method** `boolean setFluidRaw(int x, int y, int z, int fluidId)`  
  _private_
- **method** `boolean setFluidRaw(int index, int fluidId)`  
  _private_
- **ctor** `setFluidRaw(index, fluidId)`
- **method** `boolean setFluidRaw(int x, int y, int z, @Nonnull Fluid fluid)`  
  _private_
- **method** `boolean setFluidRaw(int index, @Nonnull Fluid fluid)`  
  _private_
- **method** `new SetFluids(this.x, this.y, this.z, data)`
- **ctor** `sneakyThrow(e)`
- **method** `new StampedLock()`
- **ctor** `tryOptimisticRead()`
- **ctor** `tryOptimisticRead()`
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `wrappedBuffer(bytes)`
- **ctor** `writeBoolean(true)`
- **ctor** `writeBoolean(false)`
- **ctor** `writeBoolean(true)`
- **ctor** `writeBoolean(false)`
- **ctor** `writeBytes(this.levelData)`
- **ctor** `writeBytes(this.levelData)`
- **ctor** `writeLock()`
- **ctor** `writeLock()`

