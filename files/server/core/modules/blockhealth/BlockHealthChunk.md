# server/core/modules/blockhealth/BlockHealthChunk.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/blockhealth/BlockHealthChunk.java`

## Types

### class `BlockHealthChunk`

```java
public class BlockHealthChunk implements Component<ChunkStore> /* */
```

#### Fields

- `BlockHealth bh`
- `BlockHealth bh`
- `Vector3i block`
- `FragileBlock> blockFragilityMap`
- `BlockHealth blockHealth`
- `BlockHealth blockHealth`
- `return blockHealth`
- `BlockHealth> blockHealthMap`
- `BlockPosition blockPosition`
- `ByteBuf buf`
- `ByteBuf buf`
- `BuilderCodec<BlockHealthChunk> CODEC`  
  _final_
- `BlockHealthChunk copy`
- `return copy`
- `Predicate<PlayerRef> filter`
- `FragileBlock fragileBlock`
- `int fragilityEntries`
- `< fragilityEntries`
- `int healthEntries`
- `< healthEntries`
- `int i`
- `int j`
- `Instant lastRepairGameTime`  
  _private_
- `byte SERIALIZATION_VERSION`  
  _final_
- `Vector3i vec`
- `Vector3i vec`
- `byte version`
- `int x`
- `int x`
- `int y`
- `int y`
- `int z`
- `int z`

#### Methods / Constructors

- **method** `new BlockHealth()`
- **method** `new BlockHealth()`
- **method** `new BlockHealthChunk()`
- **ctor** `buffer()`
- **ctor** `build()`
- **ctor** `clear()`
- **method** `BlockHealthChunk clone()`  
  _public_
- **method** `void createBlockDamagePackets(@Nonnull List<Packet> list)`  
  _public_
- **method** `BlockHealth damageBlock(Instant currentUptime, @Nonnull World world, @Nonnull Vector3i block, float health)`  
  _public_
- **method** `void deserialize(@Nonnull byte[] data)`  
  _public_
- **ctor** `deserialize(buf, version)`
- **ctor** `deserialize(buf, version)`
- **ctor** `for(int i = 0; i < healthEntries; i++)`
- **ctor** `for(int j = 0; j < fragilityEntries; j++)`
- **method** `new FragileBlock(fragileDuration)`
- **method** `new FragileBlock()`
- **method** `FragileBlock> getBlockFragilityMap()`
- **method** `float getBlockHealth(Vector3i block)`  
  _public_
- **method** `BlockHealth> getBlockHealthMap()`
- **ctor** `getBytesRelease(buf)`
- **ctor** `getHealth()`
- **ctor** `getKey()`
- **ctor** `getKey()`
- **ctor** `getKey()`
- **method** `Instant getLastRepairGameTime()`  
  _public_
- **ctor** `getValue()`
- **ctor** `if(value == null)`
- **ctor** `if(value == null)`
- **ctor** `if(version > 1)`
- **method** `boolean isBlockFragile(Vector3i block)`  
  _public_
- **method** `void makeBlockFragile(Vector3i blockLocation, float fragileDuration)`  
  _public_
- **method** `new Object2ObjectOpenHashMap(0)`
- **method** `new Object2ObjectOpenHashMap(0)`
- **ctor** `readByte()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **ctor** `readInt()`
- **method** `void removeBlock(@Nonnull World world, @Nonnull Vector3i block)`  
  _public_
- **method** `BlockHealth repairBlock(@Nonnull World world, @Nonnull Vector3i block, float progress)`  
  _public_
- **ctor** `requireNonNullElse(blockHealth, BlockHealth.NO_DAMAGE_INSTANCE)`
- **method** `byte[] serialize()`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **ctor** `setDurationSeconds(fragileDuration)`
- **ctor** `setLastDamageGameTime(currentUptime)`
- **method** `void setLastRepairGameTime(Instant lastRepairGameTime)`  
  _public_
- **ctor** `wrappedBuffer(data)`
- **ctor** `writeByte(2)`
- **ctor** `writeInt(vec.x)`
- **ctor** `writeInt(vec.y)`
- **ctor** `writeInt(vec.z)`
- **ctor** `writeInt(vec.x)`
- **ctor** `writeInt(vec.y)`
- **ctor** `writeInt(vec.z)`

