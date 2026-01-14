# server/core/io/handlers/login/AuthenticationPacketHandler.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/io/handlers/login/AuthenticationPacketHandler.java`

## Types

### class `AuthenticationPacketHandler`

```java
public class AuthenticationPacketHandler extends HandshakeHandler /* */
```

#### Fields

- `AuthHandlerSupplier authHandlerSupplier`  
  _final_
- `int maxPlayers`

#### Methods / Constructors

- **method** `public AuthenticationPacketHandler(@Nonnull Channel channel, @Nonnull ProtocolVersion protocolVersion, @Nonnull String language, @Nonnull AuthHandlerSupplier authHandlerSupplier, @Nonnull ClientType clientType, @Nonnull String identityToken, @Nonnull UUID uuid, @Nonnull String username, @Nullable byte[] referralData, @Nullable HostAddress referralSource)`
- **method** `PacketHandler create(Channel param1Channel, ProtocolVersion param1ProtocolVersion, String param1String, PlayerAuthentication param1PlayerAuthentication)`
- **ctor** `disconnect("Too many players!")`
- **method** `String getIdentifier()`  
  _public_
- **ctor** `getMaxPlayers()`
- **ctor** `logConnectionTimings(this.channel, "Authenticated", Level.FINE)`
- **method** `void onAuthenticated(byte[] passwordChallenge)`  
  _protected_
- **method** `void registered0(PacketHandler oldHandler)`  
  _public_
- **ctor** `registered0(oldHandler)`
- **ctor** `super(channel, protocolVersion, language, clientType, identityToken, uuid, username, referralData, referralSource)`

### interface `AuthHandlerSupplier`

```java
static interface AuthHandlerSupplier
```

#### Methods / Constructors

- **method** `PacketHandler create(Channel param1Channel, ProtocolVersion param1ProtocolVersion, String param1String, PlayerAuthentication param1PlayerAuthentication)`

