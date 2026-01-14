# server/core/io/adapter/PacketAdapters.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/io/adapter/PacketAdapters.java`

## Types

### class `PacketAdapters`

```java
public class PacketAdapters
```

#### Fields

- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `int i`
- `List<PacketFilter> inboundHandlers`  
  _final_
- `PacketFilter out`
- `return out`
- `PacketFilter out`
- `return out`
- `PacketFilter out`
- `return out`
- `PacketFilter out`
- `return out`
- `PacketFilter out`
- `return out`
- `PacketFilter out`
- `return out`
- `List<PacketFilter> outboundHandlers`  
  _final_
- `return true`

#### Methods / Constructors

- **method** `boolean __handleInbound(PacketHandler player, Packet packet)`  
  _static_
- **method** `boolean __handleOutbound(PacketHandler player, Packet packet)`  
  _static_
- **ctor** `accept(packetListener, packet)`
- **ctor** `accept(packetListener, packet)`
- **ctor** `add(predicate)`
- **ctor** `add(predicate)`
- **ctor** `catch(Throwable t)`
- **method** `void deregisterInbound(PacketFilter predicate)`  
  _static_
- **method** `void deregisterOutbound(PacketFilter predicate)`  
  _static_
- **ctor** `for(int i = 0; i < list.size()`
- **method** `return handle(inboundHandlers, player, packet)`
- **method** `boolean handle(@Nonnull List<PacketFilter> list, PacketHandler player, T packet)`
- **method** `return handle(outboundHandlers, player, packet)`
- **ctor** `if(packetHandler instanceof GamePacketHandler)`
- **ctor** `if(packetHandler instanceof GamePacketHandler)`
- **method** `new IllegalArgumentException("That handler was not registered to inbound!")`
- **method** `new IllegalArgumentException("That handler was not registered to outbound!")`
- **ctor** `log("Failed to test packet %s against %s:", packet, player)`
- **method** `PacketFilter registerInbound(@Nonnull PacketWatcher watcher)`  
  _static_
- **ctor** `registerInbound(out)`
- **method** `void registerInbound(PacketFilter predicate)`  
  _static_
- **method** `PacketFilter registerInbound(@Nonnull PlayerPacketFilter filter)`  
  _static_
- **ctor** `registerInbound(out)`
- **method** `PacketFilter registerInbound(@Nonnull PlayerPacketWatcher watcher)`  
  _static_
- **ctor** `registerInbound(out)`
- **method** `PacketFilter registerOutbound(@Nonnull PacketWatcher watcher)`  
  _static_
- **ctor** `registerOutbound(out)`
- **method** `void registerOutbound(PacketFilter predicate)`  
  _static_
- **method** `PacketFilter registerOutbound(@Nonnull PlayerPacketFilter filter)`  
  _static_
- **ctor** `registerOutbound(out)`
- **method** `PacketFilter registerOutbound(@Nonnull PlayerPacketWatcher watcher)`  
  _static_
- **ctor** `registerOutbound(out)`

