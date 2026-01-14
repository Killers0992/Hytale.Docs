# server/core/event/events/player/PlayerSetupConnectEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/event/events/player/PlayerSetupConnectEvent.java`

## Types

### class `PlayerSetupConnectEvent`

```java
public class PlayerSetupConnectEvent implements IEvent<Void>, ICancellable /* */
```

#### Fields

- `PlayerAuthentication auth`  
  _final_
- `boolean cancelled`  
  _private_
- `ClientReferral clientReferral`  
  _private_
- `String DEFAULT_REASON`  
  _final_
- `int MAX_REFERRAL_DATA_SIZE`
- `PacketHandler packetHandler`  
  _final_
- `String reason`  
  _private_
- `byte[] referralData`  
  _final_
- `HostAddress referralSource`  
  _final_
- `String username`  
  _final_
- `UUID uuid`  
  _final_

#### Methods / Constructors

- **method** `PlayerAuthentication getAuth()`  
  _public_
- **method** `ClientReferral getClientReferral()`  
  _public_
- **method** `PacketHandler getPacketHandler()`  
  _public_
- **method** `String getReason()`  
  _public_
- **method** `byte[] getReferralData()`  
  _public_
- **method** `HostAddress getReferralSource()`  
  _public_
- **method** `String getUsername()`  
  _public_
- **method** `UUID getUuid()`  
  _public_
- **ctor** `if(port <= 0 || port > 65535)`
- **ctor** `if(data != null && data.length > 4096)`
- **method** `new IllegalArgumentException("Port must be between 1 and 65535")`
- **method** `boolean isCancelled()`  
  _public_
- **method** `boolean isReferralConnection()`  
  _public_
- **method** `public PlayerSetupConnectEvent(PacketHandler packetHandler, String username, UUID uuid, PlayerAuthentication auth, byte[] referralData, HostAddress referralSource)`
- **method** `void referToServer(@Nonnull String host, int port)`  
  _public_
- **ctor** `referToServer(host, port, null)`
- **method** `void referToServer(@Nonnull String host, int port, @Nullable byte[] data)`  
  _public_
- **ctor** `requireNonNull(host, "Host cannot be null")`
- **ctor** `requireNonNull(reason, "Reason can't be null")`
- **ctor** `return(this.referralData != null && this.referralData.length > 0)`
- **method** `void setCancelled(boolean cancelled)`  
  _public_
- **method** `void setReason(String reason)`  
  _public_
- **method** `String toString()`  
  _public_

