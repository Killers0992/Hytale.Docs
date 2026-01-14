# protocol/io/netty/PacketDecoder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/io/netty/PacketDecoder.java`

## Types

### class `PacketDecoder`

```java
public class PacketDecoder extends ByteToMessageDecoder /* */
```

#### Fields

- `int LENGTH_PREFIX_SIZE`  
  _final_
- `int MIN_FRAME_SIZE`  
  _final_
- `int PACKET_ID_SIZE`  
  _final_
- `int packetId`
- `PacketRegistry.PacketInfo packetInfo`
- `int payloadLength`
- `PacketStatsRecorder statsRecorder`

#### Methods / Constructors

- **ctor** `catch(ProtocolException e)`
- **ctor** `catch(IndexOutOfBoundsException e)`
- **method** `void decode(@Nonnull ChannelHandlerContext ctx, @Nonnull ByteBuf in, @Nonnull List<Object> out)`  
  _protected_
- **ctor** `get()`
- **ctor** `getById(packetId)`
- **ctor** `if(payloadLength < 0 || payloadLength > 1677721600)`
- **ctor** `if(packetInfo == null)`
- **ctor** `if(statsRecorder == null)`
- **ctor** `markReaderIndex()`
- **ctor** `readIntLE()`
- **ctor** `readIntLE()`
- **ctor** `resetReaderIndex()`

