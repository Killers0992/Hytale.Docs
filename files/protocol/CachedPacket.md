# protocol/CachedPacket.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/CachedPacket.java`

## Types

### class `CachedPacket`

```java
final class CachedPacket extends Packet> /* */ implements Packet, AutoCloseable /* */ implements Packet, AutoCloseable /* */
```

#### Fields

- `ByteBuf buf`
- `ByteBuf cachedBytes`  
  _final_
- `int packetId`  
  _final_
- `Class<T> packetType`  
  _final_

#### Methods / Constructors

- **ctor** `buffer()`
- **method** `CachedPacket<T> cache(@Nonnull T packet)`
- **method** `private CachedPacket(Class<T> packetType, int packetId, ByteBuf cachedBytes)`
- **method** `void close()`  
  _public_
- **method** `int computeSize()`  
  _public_
- **method** `int getCachedSize()`  
  _public_
- **method** `int getId()`  
  _public_
- **method** `Class<T> getPacketType()`  
  _public_
- **ctor** `if(packet instanceof CachedPacket)`
- **method** `new IllegalArgumentException("Cannot cache a CachedPacket")`
- **method** `new IllegalStateException("CachedPacket buffer was released before serialization completed")`
- **ctor** `readableBytes()`
- **ctor** `readableBytes()`
- **ctor** `release()`
- **ctor** `serialize(buf)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_

