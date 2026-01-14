# server/core/universe/world/WorldNotificationHandler.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/WorldNotificationHandler.java`

## Types

### class `WorldNotificationHandler`

```java
public class WorldNotificationHandler
```

#### Fields

- `long indexChunk`
- `long indexChunk`
- `long indexChunk`
- `World world`  
  _final_

#### Methods / Constructors

- **method** `UpdateBlockDamage getBlockDamagePacket(int x, int y, int z, float health, float healthDelta)`  
  _public_
- **method** `SpawnBlockParticleSystem getBlockParticlePacket(double x, double y, double z, int id, @Nonnull BlockParticleEvent particleType)`  
  _public_
- **method** `new IllegalArgumentException("Y value is outside the world! " + x + ", " + y + ", " + z)`
- **method** `new IllegalArgumentException("Y value is outside the world! " + x + ", " + y + ", " + z)`
- **ctor** `indexChunkFromBlock(x, z)`
- **ctor** `indexChunkFromBlock(x, z)`
- **ctor** `indexChunkFromBlock(x, z)`
- **ctor** `removeForReload(indexChunk)`
- **method** `void sendBlockParticle(double x, double y, double z, int id, @Nonnull BlockParticleEvent particleType)`  
  _public_
- **method** `void sendBlockParticle(@Nonnull PlayerRef playerRef, double x, double y, double z, int id, @Nonnull BlockParticleEvent particleType)`  
  _public_
- **method** `void sendPacketIfChunkLoaded(@Nonnull Packet packet, int x, int z)`  
  _public_
- **ctor** `sendPacketIfChunkLoaded(packet, indexChunk)`
- **method** `void sendPacketIfChunkLoaded(@Nonnull Packet packet, long indexChunk)`  
  _public_
- **method** `void sendPacketIfChunkLoaded(@Nonnull Packet packet, int x, int z, @Nullable Predicate<PlayerRef> filter)`  
  _public_
- **ctor** `sendPacketIfChunkLoaded(packet, indexChunk, filter)`
- **method** `void sendPacketIfChunkLoaded(@Nonnull Packet packet, long indexChunk, @Nullable Predicate<PlayerRef> filter)`  
  _public_
- **method** `void sendPacketIfChunkLoaded(@Nonnull PlayerRef player, @Nonnull Packet packet, int x, int z)`  
  _private_
- **ctor** `sendPacketIfChunkLoaded(player, packet, indexChunk)`
- **method** `void sendPacketIfChunkLoaded(@Nonnull PlayerRef playerRef, @Nonnull Packet packet, long indexChunk)`  
  _private_
- **method** `void updateBlockDamage(int x, int y, int z, float health, float healthDelta)`  
  _public_
- **method** `void updateBlockDamage(int x, int y, int z, float health, float healthDelta, @Nullable Predicate<PlayerRef> filter)`  
  _public_
- **method** `void updateChunk(long indexChunk)`  
  _public_
- **method** `void updateState(int x, int y, int z, BlockState state, BlockState oldState)`  
  _public_
- **ctor** `updateState(x, y, z, state, oldState, null)`
- **method** `void updateState(int x, int y, int z, BlockState state, BlockState oldState, @Nullable Predicate<PlayerRef> skip)`  
  _public_
- **method** `public WorldNotificationHandler(@Nonnull World world)`
- **ctor** `write(packet)`
- **ctor** `write(packet)`
- **ctor** `write(packet)`

