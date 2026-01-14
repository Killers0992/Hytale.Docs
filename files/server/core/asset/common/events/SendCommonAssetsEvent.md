# server/core/asset/common/events/SendCommonAssetsEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/common/events/SendCommonAssetsEvent.java`

## Types

### class `SendCommonAssetsEvent`

```java
public class SendCommonAssetsEvent implements IAsyncEvent<Void> /* */
```

#### Fields

- `Asset[] assets`  
  _final_
- `PacketHandler packetHandler`  
  _final_

#### Methods / Constructors

- **method** `PacketHandler getPacketHandler()`  
  _public_
- **method** `Asset[] getRequestedAssets()`  
  _public_
- **method** `public SendCommonAssetsEvent(PacketHandler packetHandler, Asset[] assets)`
- **method** `String toString()`  
  _public_

