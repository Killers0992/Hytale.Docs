# server/core/io/handlers/InitialPacketHandler.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/io/handlers/InitialPacketHandler.java`

## Types

### class `InitialPacketHandler`

```java
public class InitialPacketHandler extends PacketHandler /* */
```

#### Fields

- `Options.AuthMode authMode`
- `byte[] challenge`
- `return challenge`
- `String clientProtocolHash`
- `AuthenticationPacketHandler.AuthHandlerSupplier EDITOR_PACKET_HANDLER_SUPPLIER`  
  _static_
- `String expectedHash`
- `boolean hasIdentityToken`
- `Duration initialTimeout`
- `boolean isEditorClient`
- `boolean isTcpConnection`
- `String language`
- `int MAX_REFERRAL_DATA_SIZE`  
  _final_
- `return null`
- `return null`
- `UUID ownerUuid`
- `String password`
- `byte[] passwordChallenge`
- `ProtocolVersion protocolVersion`
- `boolean receivedConnect`  
  _private_
- `PasswordPacketHandler.SetupHandlerSupplier setupSupplier`
- `AuthenticationPacketHandler.AuthHandlerSupplier supplier`

#### Methods / Constructors

- **method** `void accept(@Nonnull Packet packet)`  
  _public_
- **ctor** `clearTimeout()`
- **ctor** `closeApplicationConnection(this.channel)`
- **ctor** `closeConnection(this.channel)`
- **method** `void disconnect(@Nonnull String message)`  
  _public_
- **ctor** `disconnect(message)`
- **ctor** `disconnect("Incompatible protocol!\nServer: " + expectedHash + "\nClient: " + clientProtocolHash)`
- **ctor** `disconnect("Server is shutting down!")`
- **ctor** `disconnect("Missing UUID")`
- **ctor** `disconnect("Missing username")`
- **ctor** `disconnect("Referral data exceeds maximum size of 4096 bytes")`
- **ctor** `disconnect("TCP connections only support insecure authentication. Use QUIC for authenticated connections.")`
- **ctor** `disconnect("Editor isn't supported on this server!")`
- **ctor** `disconnect("This server requires authentication!")`
- **ctor** `disconnect("Offline mode is only available in singleplayer.")`
- **ctor** `disconnect("This world is in offline mode and only the owner can connect.")`
- **ctor** `generatePasswordChallengeIfNeeded(packet.uuid)`
- **method** `byte[] generatePasswordChallengeIfNeeded(UUID playerUuid)`  
  _private_
- **method** `String getIdentifier()`  
  _public_
- **ctor** `getInitialTimeout()`
- **ctor** `getPassword()`
- **ctor** `getUuid()`
- **method** `void handle(@Nonnull Connect packet)`  
  _public_
- **method** `void handle(@Nonnull Disconnect packet)`  
  _public_
- **ctor** `if(this.receivedConnect)`
- **ctor** `if(isTcpConnection)`
- **ctor** `if(packet.uuid == null)`
- **ctor** `if(packet.referralData != null && packet.referralData.length > 4096)`
- **ctor** `if(hasIdentityToken && authMode == Options.AuthMode.AUTHENTICATED)`
- **ctor** `if(isTcpConnection)`
- **ctor** `if(isEditorClient && supplier == null)`
- **ctor** `if(authMode == Options.AuthMode.AUTHENTICATED)`
- **ctor** `if(authMode == Options.AuthMode.OFFLINE)`
- **ctor** `if(!Constants.SINGLEPLAYER)`
- **ctor** `if(Constants.SINGLEPLAYER)`
- **method** `public InitialPacketHandler(@Nonnull Channel channel)`
- **ctor** `logConnectionTimings(this.channel, "Registered", Level.FINE)`
- **ctor** `logConnectionTimings(this.channel, "Connect", Level.FINE)`
- **ctor** `nextBytes(challenge)`
- **method** `new ProtocolVersion(clientProtocolHash)`
- **method** `void registered0(PacketHandler oldHandler)`  
  _public_
- **ctor** `setClientDisconnectType(packet.type)`
- **ctor** `super(channel, null)`
- **ctor** `valueOf(Options.AUTH_MODE)`

