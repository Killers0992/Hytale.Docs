# server/core/io/handlers/GenericPacketHandler.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/io/handlers/GenericPacketHandler.java`

## Types

### class `GenericPacketHandler`

```java
abstract class GenericPacketHandler extends PacketHandler /* */
```

#### Fields

- `Consumer[] arrayOfConsumer`
- `Consumer<Packet> EMPTY_CONSUMER`  
  _final_
- `Consumer<Packet> handler`
- `Consumer<Packet>[] handlers`  
  _private_
- `List<SubPacketHandler> packetHandlers`  
  _final_
- `int packetId`

#### Methods / Constructors

- **method** `void accept(@Nonnull Packet packet)`  
  _final_
- **ctor** `accept(packet)`
- **ctor** `add(subPacketHandler)`
- **ctor** `arraycopy(this.handlers, 0, arrayOfConsumer, 0, this.handlers.length)`
- **ctor** `catch(Throwable e)`
- **ctor** `for(int packetId : packetIds)`
- **method** `public GenericPacketHandler(@Nonnull Channel channel, @Nonnull ProtocolVersion protocolVersion)`
- **ctor** `getId()`
- **ctor** `if(packetId >= this.handlers.length)`
- **ctor** `if(handler != null)`
- **method** `Consumer<Packet>[] newHandlerArray(int size)`  
  _static_
- **ctor** `newHandlerArray(0)`
- **ctor** `newHandlerArray(packetId + 1)`
- **method** `new ObjectArrayList()`
- **method** `void registerHandler(int packetId, @Nonnull Consumer<Packet> handler)`  
  _public_
- **ctor** `registerHandler(packetId, EMPTY_CONSUMER)`
- **method** `void registerNoOpHandlers(@Nonnull int... packetIds)`  
  _public_
- **method** `void registerSubPacketHandler(SubPacketHandler subPacketHandler)`  
  _public_
- **ctor** `super(channel, protocolVersion)`

