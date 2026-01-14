# server/core/event/events/player/PlayerSetupDisconnectEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/event/events/player/PlayerSetupDisconnectEvent.java`

## Types

### class `PlayerSetupDisconnectEvent`

```java
public class PlayerSetupDisconnectEvent implements IEvent<Void>
```

#### Fields

- `PlayerAuthentication auth`  
  _final_
- `PacketHandler.DisconnectReason disconnectReason`  
  _final_
- `String username`  
  _final_
- `UUID uuid`  
  _final_

#### Methods / Constructors

- **method** `PlayerAuthentication getAuth()`  
  _public_
- **method** `PacketHandler.DisconnectReason getDisconnectReason()`  
  _public_
- **method** `String getUsername()`  
  _public_
- **method** `UUID getUuid()`  
  _public_
- **method** `public PlayerSetupDisconnectEvent(String username, UUID uuid, PlayerAuthentication auth, PacketHandler.DisconnectReason disconnectReason)`
- **method** `String toString()`  
  _public_

