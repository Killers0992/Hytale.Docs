# server/core/io/handlers/login/PasswordPacketHandler.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/io/handlers/login/PasswordPacketHandler.java`

## Types

### class `PasswordPacketHandler`

```java
public class PasswordPacketHandler extends GenericConnectionPacketHandler /* */
```

#### Fields

- `int attemptsRemaining`  
  _private_
- `byte[] challenge`
- `return challenge`
- `int CHALLENGE_LENGTH`  
  _final_
- `byte[] clientHash`
- `MessageDigest digest`
- `byte[] expectedHash`
- `HytaleLogger LOGGER`  
  _final_
- `int MAX_PASSWORD_ATTEMPTS`  
  _final_
- `return null`
- `String password`
- `int PASSWORD_TIMEOUT_SECONDS`  
  _final_
- `byte[] passwordChallenge`  
  _private_
- `UUID playerUuid`  
  _final_
- `Duration playTimeout`
- `byte[] referralData`  
  _final_
- `HostAddress referralSource`  
  _final_
- `SetupHandlerSupplier setupHandlerSupplier`  
  _final_
- `String username`  
  _final_

#### Methods / Constructors

- **method** `void accept(@Nonnull Packet packet)`  
  _public_
- **ctor** `catch(NoSuchAlgorithmException e)`
- **ctor** `clearTimeout()`
- **ctor** `closeApplicationConnection(this.channel)`
- **ctor** `computePasswordHash(this.passwordChallenge, password)`
- **method** `byte[] computePasswordHash(byte[] challenge, String password)`  
  _static_
- **method** `PacketHandler create(Channel param1Channel, ProtocolVersion param1ProtocolVersion, String param1String, PlayerAuthentication param1PlayerAuthentication)`
- **ctor** `digest()`
- **ctor** `disconnect("Protocol error: unexpected PasswordResponse")`
- **ctor** `disconnect("Invalid password response")`
- **ctor** `disconnect("Server configuration error")`
- **ctor** `disconnect("Server error")`
- **ctor** `disconnect("Too many failed password attempts")`
- **ctor** `forEnclosingClass()`
- **ctor** `generateChallenge()`
- **method** `byte[] generateChallenge()`  
  _static_
- **method** `String getIdentifier()`  
  _public_
- **ctor** `getInstance("SHA-256")`
- **ctor** `getPassword()`
- **ctor** `getPlayTimeout()`
- **method** `void handle(@Nonnull Disconnect packet)`  
  _public_
- **method** `void handle(@Nonnull PasswordResponse packet)`  
  _public_
- **ctor** `if(this.passwordChallenge == null || this.passwordChallenge.length == 0)`
- **ctor** `if(this.passwordChallenge == null || this.passwordChallenge.length == 0)`
- **ctor** `if(clientHash == null || clientHash.length == 0)`
- **ctor** `if(expectedHash == null)`
- **ctor** `if(this.attemptsRemaining <= 0)`
- **ctor** `if(this.referralData != null)`
- **ctor** `if(this.referralSource != null)`
- **ctor** `log("No password required for %s, proceeding to setup", this.username)`
- **ctor** `log("Waiting for password response from %s", this.username)`
- **ctor** `log("Password validation failed - no password configured but challenge was sent")`
- **ctor** `log("Failed to compute password hash")`
- **ctor** `nextBytes(challenge)`
- **method** `public PasswordPacketHandler(@Nonnull Channel channel, @Nonnull ProtocolVersion protocolVersion, @Nonnull String language, @Nonnull UUID playerUuid, @Nonnull String username, @Nullable byte[] referralData, @Nullable HostAddress referralSource, @Nullable byte[] passwordChallenge, @Nonnull SetupHandlerSupplier setupHandlerSupplier)`
- **method** `new PlayerAuthentication(this.playerUuid, this.username)`
- **ctor** `proceedToSetup()`
- **ctor** `proceedToSetup()`
- **method** `void proceedToSetup()`  
  _private_
- **method** `void registered0(PacketHandler oldHandler)`  
  _public_
- **ctor** `setClientDisconnectType(packet.type)`
- **ctor** `setReferralData(this.referralData)`
- **ctor** `setReferralSource(this.referralSource)`
- **ctor** `super(channel, protocolVersion, language)`
- **ctor** `update(challenge)`

### interface `SetupHandlerSupplier`

```java
static interface SetupHandlerSupplier
```

#### Methods / Constructors

- **method** `PacketHandler create(Channel param1Channel, ProtocolVersion param1ProtocolVersion, String param1String, PlayerAuthentication param1PlayerAuthentication)`

