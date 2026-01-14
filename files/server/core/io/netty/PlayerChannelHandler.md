# server/core/io/netty/PlayerChannelHandler.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/io/netty/PlayerChannelHandler.java`

## Types

### class `PlayerChannelHandler`

```java
public class PlayerChannelHandler extends ChannelInboundHandlerAdapter /* */
```

#### Fields

- `PacketHandler handler`  
  _final_
- `Packet packet`

#### Methods / Constructors

- **method** `void channelInactive(ChannelHandlerContext ctx)`  
  _public_
- **method** `void channelRead(ChannelHandlerContext ctx, Object msg)`  
  _public_
- **ctor** `closed(ctx)`
- **method** `PacketHandler getHandler()`  
  _public_
- **ctor** `handle(packet)`
- **ctor** `logCloseMessage()`
- **method** `public PlayerChannelHandler(PacketHandler handler)`

