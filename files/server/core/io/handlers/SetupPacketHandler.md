# server/core/io/handlers/SetupPacketHandler.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/io/handlers/SetupPacketHandler.java`

## Types

### class `SetupPacketHandler`

```java
public class SetupPacketHandler extends GenericConnectionPacketHandler /* */
```

#### Fields

- `PlayerCommonAssets assets`  
  _private_
- `ClientReferral clientReferral`
- `int clientViewRadiusChunks`  
  _private_
- `PlayerSetupDisconnectEvent> dispatcher`
- `boolean enableCompression`
- `PlayerSetupConnectEvent event`
- `CompletableFuture<Void> future`
- `CompletableFuture<Void> future`
- `return null`
- `return null`
- `PlayerRef otherPlayer`
- `Channel otherPlayerChannel`
- `boolean receivedRequest`  
  _private_
- `Ref<EntityStore> reference`
- `byte[] referralData`  
  _final_
- `HostAddress referralSource`  
  _final_
- `CompletableFuture<Void> removalFuture`
- `Asset[] requiredAssets`
- `HytaleServerConfig serverConfig`
- `String username`  
  _final_
- `UUID uuid`  
  _final_
- `World world`
- `WorldSettings worldSettings`

#### Methods / Constructors

- **method** `void accept(@Nonnull Packet packet)`  
  _public_
- **ctor** `catch(com.hypixel.hytale.server.core.cosmetics.CosmeticsModule.InvalidSkinException e)`
- **ctor** `clearTimeout()`
- **ctor** `closeApplicationConnection(this.channel)`
- **method** `void closed(ChannelHandlerContext ctx)`  
  _public_
- **ctor** `closed(ctx)`
- **ctor** `disconnect("You logged in again with the account!")`
- **ctor** `disconnect("You logged in again with the account!")`
- **ctor** `disconnect("You are already logged in on that account!")`
- **ctor** `disconnect("An exception occurred while trying to login!")`
- **ctor** `disconnect("An exception occurred when adding to the universe!")`
- **ctor** `dispatchFor(PlayerSetupDisconnectEvent.class)`
- **ctor** `dump(true, false)`
- **ctor** `getChannel()`
- **ctor** `getClientReferral()`
- **ctor** `getConfig()`
- **method** `String getIdentifier()`  
  _public_
- **ctor** `getPlayer(this.uuid)`
- **ctor** `getReference()`
- **ctor** `getReferralData()`
- **ctor** `getReferralSource()`
- **ctor** `getRequiredAssets()`
- **ctor** `getUsername()`
- **ctor** `getUuid()`
- **ctor** `getWorld()`
- **method** `void handle(@Nonnull Disconnect packet)`  
  _public_
- **method** `void handle(@Nonnull RequestAssets packet)`  
  _public_
- **method** `void handle(@Nonnull ViewRadius packet)`  
  _public_
- **method** `void handle(@Nonnull PlayerOptions packet)`  
  _public_
- **ctor** `if(referralData != null && referralData.length > 0)`
- **ctor** `if(this.referralData != null && this.referralData.length > 0)`
- **ctor** `if(clientReferral != null)`
- **ctor** `if(otherPlayer != null)`
- **ctor** `if(reference != null)`
- **ctor** `if(world != null)`
- **ctor** `if(Constants.SINGLEPLAYER)`
- **ctor** `if(packet.skin != null)`
- **method** `new IllegalArgumentException("Received duplicate RequestAssets!")`
- **method** `new IllegalArgumentException("Hasn't received RequestAssets yet!")`
- **ctor** `isLocalConnection()`
- **ctor** `join()`
- **ctor** `log("No players left on singleplayer server shutting down!")`
- **ctor** `log("Owner left the singleplayer server shutting down!")`
- **ctor** `logConnectionTimings(this.channel, "Load Player Config", Level.FINE)`
- **ctor** `logConnectionTimings(this.channel, "Request Assets", Level.FINE)`
- **ctor** `logConnectionTimings(this.channel, "Send Common Assets", Level.FINE)`
- **ctor** `logConnectionTimings(this.channel, "Send Config Assets", Level.FINE)`
- **ctor** `logConnectionTimings(this.channel, "Player Options", Level.FINE)`
- **ctor** `logConnectionTimings(this.channel, "Add To Universe", Level.FINE)`
- **method** `new PlayerCommonAssets(requiredAssets)`
- **method** `void registered0(@Nonnull PacketHandler oldHandler)`  
  _public_
- **method** `new RuntimeException("Exception when player was joining", throwable)`
- **method** `new RuntimeException("Exception when player adding to universe", throwable)`
- **ctor** `sendAssets(this)`
- **ctor** `sendTranslations(this, this.language)`
- **ctor** `setClientDisconnectType(packet.type)`
- **ctor** `setCompressionEnabled(enableCompression)`
- **method** `public SetupPacketHandler(@Nonnull Channel channel, @Nonnull ProtocolVersion protocolVersion, String language, UUID uuid, String username)`
- **method** `public SetupPacketHandler(@Nonnull Channel channel, @Nonnull ProtocolVersion protocolVersion, String language, UUID uuid, String username, byte[] referralData, HostAddress referralSource)`
- **method** `public SetupPacketHandler(@Nonnull Channel channel, @Nonnull ProtocolVersion protocolVersion, String language, @Nonnull PlayerAuthentication auth)`
- **ctor** `shutdownServer()`
- **ctor** `shutdownServer()`
- **ctor** `super(channel, protocolVersion, language)`
- **ctor** `super(channel, protocolVersion, language)`
- **ctor** `validateSkin(packet.skin)`
- **method** `new WorldSettings()`

