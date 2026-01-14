# server/core/io/handlers/game/GamePacketHandler.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/io/handlers/game/GamePacketHandler.java`

## Types

### class `GamePacketHandler`

```java
public class GamePacketHandler extends GenericPacketHandler implements IPacketHandler
```

#### Fields

- `Vector3d blockCenter`
- `BlockChunk blockChunk`
- `BlockRotation blockRotation`
- `long chunkIndex`
- `Ref<ChunkStore> chunkReference`
- `Store<ChunkStore> chunkStore`
- `String clientPlacedBlockTypeKey`
- `PlayerSettings> componentType`
- `HytaleServerConfig config`
- `Ref<EntityStore> entityReference`
- `EntityTrackerSystems.EntityViewer entityViewerComponent`
- `char firstChar`
- `CompletableFuture<Void> future`
- `String heldBlockKey`
- `BlockType heldBlockType`
- `Deque<SyncInteractionChain> interactionPacketQueue`  
  _final_
- `Inventory inventory`
- `ItemStack itemInHand`
- `MapMarker marker`
- `String message`
- `ModelAsset modelAsset`
- `MovementStatesComponent movementStatesComponent`
- `ObjectArrayList objectArrayList`
- `PageManager pageManager`
- `PendingTeleport pendingTeleport`
- `PlayerWorldData perWorldData`
- `Player playerComponent`  
  _private_
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `PlayerInput playerInputComponent`
- `PlayerRef playerRef`  
  _private_
- `UUID playerUUID`
- `Vector3d position`
- `List<InetSocketAddress> publicAddresses`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `double RELATIVE_POSITION_DELTA_SCALE`  
  _final_
- `BlockSection section`
- `Message sentMessage`
- `SingleplayerModule singleplayerModule`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Window> supplier`
- `PlayerRef target`
- `Vector3i targetBlock`
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `UpdateMachinimaScene updatePacket`
- `UpdateWindow updateWindowPacket`
- `int viewRadiusChunks`
- `Window window`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `WorldMapTracker worldMapTracker`
- `WorldMapTracker worldMapTracker`

#### Methods / Constructors

- **ctor** `addAll(this.interactionPacketQueue, packet.updates)`
- **method** `new BlockRotation(packet.rotation.rotationYaw, packet.rotation.rotationPitch, packet.rotation.rotationRoll)`
- **ctor** `charAt(0)`
- **ctor** `close()`
- **ctor** `closeApplicationConnection(this.channel)`
- **method** `void closed(ChannelHandlerContext ctx)`  
  _public_
- **ctor** `closed(ctx)`
- **ctor** `closeWindow(packet.id)`
- **method** `void disconnect(@Nonnull String message)`  
  _public_
- **ctor** `disconnect(message)`
- **ctor** `disconnect("Sent impossible position data!")`
- **ctor** `disconnect("Sent impossible orientation data!")`
- **ctor** `disconnect("Incorrect teleportId")`
- **ctor** `disconnect("Invalid teleport")`
- **ctor** `disconnect("Invalid chat message packet! Message was empty.")`
- **ctor** `disconnect("You are not allowed to use TeleportToWorldMapMarker!")`
- **ctor** `disconnect("You are not allowed to use TeleportToWorldMapMarker!")`
- **ctor** `disconnect0(message)`
- **ctor** `for(HostAddress host : packet.hosts)`
- **ctor** `forEach(SubPacketHandler::registerHandlers)`
- **method** `public GamePacketHandler(@Nonnull Channel channel, @Nonnull ProtocolVersion protocolVersion, @Nonnull PlayerAuthentication auth)`
- **ctor** `get(packet.type)`
- **ctor** `get()`
- **ctor** `get(packet.id)`
- **ctor** `getAsset(heldBlockKey)`
- **ctor** `getAsset(packet.modelId)`
- **ctor** `getBlockKey()`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getConfig()`
- **ctor** `getId()`
- **method** `String getIdentifier()`  
  _public_
- **method** `Deque<SyncInteractionChain> getInteractionPacketQueue()`  
  _public_
- **ctor** `getInventory()`
- **ctor** `getItemInHand()`
- **ctor** `getPageManager()`
- **method** `PlayerRef getPlayerRef()`  
  _public_
- **ctor** `getPlayerSettingsComponentType()`
- **ctor** `getPosition()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getSectionAtBlockY(targetBlock.y)`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getUuid()`
- **ctor** `getWindow(packet.id)`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorldMapTracker()`
- **ctor** `getWorldMapTracker()`
- **method** `void handle(@Nonnull Disconnect packet)`  
  _public_
- **method** `void handle(@Nonnull MouseInteraction packet)`  
  _public_
- **method** `void handle(@Nonnull ClientMovement packet)`  
  _public_
- **method** `void handle(@Nonnull ChatMessage packet)`  
  _public_
- **method** `void handle(@Nonnull RequestAssets packet)`  
  _public_
- **method** `void handle(@Nonnull CustomPageEvent packet)`  
  _public_
- **method** `void handle(@Nonnull ViewRadius packet)`  
  _public_
- **method** `void handle(@Nonnull UpdateLanguage packet)`  
  _public_
- **method** `void handle(@Nonnull ClientOpenWindow packet)`  
  _protected_
- **method** `void handle(@Nonnull SendWindowAction packet)`  
  _public_
- **method** `void handle(@Nonnull SyncPlayerPreferences packet)`  
  _public_
- **method** `void handle(@Nonnull ClientPlaceBlock packet)`  
  _public_
- **method** `void handle(@Nonnull RemoveMapMarker packet)`  
  _public_
- **method** `void handle(@Nonnull CloseWindow packet)`  
  _public_
- **method** `void handle(@Nonnull UpdateServerAccess packet)`  
  _public_
- **method** `void handle(@Nonnull SetServerAccess packet)`  
  _public_
- **method** `void handle(@Nonnull RequestMachinimaActorModel packet)`  
  _public_
- **method** `void handle(@Nonnull UpdateMachinimaScene packet)`  
  _public_
- **method** `void handle(@Nonnull ClientReady packet)`  
  _public_
- **method** `void handle(@Nonnull UpdateWorldMapVisible packet)`  
  _public_
- **method** `void handle(@Nonnull TeleportToWorldMapMarker packet)`  
  _public_
- **method** `void handle(@Nonnull TeleportToWorldMapPosition packet)`  
  _public_
- **method** `void handle(@Nonnull SyncInteractionChains packet)`  
  _public_
- **method** `void handle(@Nonnull MountMovement packet)`  
  _public_
- **method** `void handle(@Nonnull SetPaused packet)`  
  _public_
- **method** `void handle(@Nonnull RequestFlyCameraMode packet)`  
  _public_
- **ctor** `handleClientReady(false)`
- **ctor** `handleEvent(ref, store, packet)`
- **ctor** `if(this.playerRef != null)`
- **ctor** `if(playerInputComponent == null)`
- **ctor** `if(packet.movementStates != null)`
- **ctor** `if(packet.velocity != null)`
- **ctor** `if(pendingTeleport != null)`
- **ctor** `if(packet.teleportAck == null)`
- **ctor** `if(packet.mountedTo != 0)`
- **ctor** `if(packet.riderMovementStates != null)`
- **ctor** `if(packet.bodyOrientation != null)`
- **ctor** `if(packet.lookOrientation != null)`
- **ctor** `if(packet.wishMovement != null)`
- **ctor** `if(packet.absolutePosition != null)`
- **method** `else if(packet.relativePosition != null)`
- **ctor** `if(packet.relativePosition.x != 0 || packet.relativePosition.y != 0 || packet.relativePosition.z != 0 || packet.movementStates != null)`
- **ctor** `if(firstChar == '/')`
- **method** `else if(firstChar == '.')`
- **ctor** `if(throwable != null)`
- **ctor** `if(updateWindowPacket != null)`
- **ctor** `if(window == null)`
- **ctor** `if(chunkReference == null)`
- **ctor** `if(blockChunk == null)`
- **ctor** `if(section == null)`
- **ctor** `if(itemInHand == null)`
- **ctor** `if(heldBlockKey == null)`
- **ctor** `if(packet.placedBlockId != -1)`
- **ctor** `if(config != null)`
- **ctor** `if(packet.readyForChunks && !packet.readyForGameplay && future != null)`
- **ctor** `if(packet.readyForGameplay)`
- **ctor** `if(marker != null)`
- **ctor** `if(packet.entering)`
- **method** `new IllegalArgumentException("UpdateServerAccess can only be used in singleplayer!")`
- **method** `new IllegalArgumentException("UpdateServerAccess can only be by the owner of the singleplayer world!")`
- **method** `new IllegalArgumentException("SetServerAccess can only be used in singleplayer!")`
- **method** `new IllegalArgumentException("SetServerAccess can only be used by the owner of the singleplayer world!")`
- **ctor** `indexChunkFromBlock(targetBlock.x, targetBlock.z)`
- **ctor** `invalidateBlock(targetBlock.x, targetBlock.y, targetBlock.z)`
- **ctor** `invalidateBlock(targetBlock.x, targetBlock.y, targetBlock.z)`
- **ctor** `populateSubPacketHandlers(this)`
- **ctor** `registerHandlers()`
- **method** `void registerHandlers()`  
  _protected_
- **ctor** `removeLastDeath(packet.markerId)`
- **ctor** `removePlayer(this.playerRef)`
- **ctor** `removePlayer(this.playerRef)`
- **ctor** `requestServerAccess(packet.access)`
- **method** `new RuntimeException("Unable to process ClientOpenWindow packet. Window type is not supported!")`
- **ctor** `save(config)`
- **ctor** `sendMessage(sentMessage)`
- **ctor** `setClientDisconnectType(packet.type)`
- **ctor** `setClientHasWorldMapVisible(packet.visible)`
- **ctor** `setClientViewRadius(viewRadiusChunks)`
- **ctor** `setLanguage(packet.language)`
- **ctor** `setMovementStates(packet.movementStates)`
- **ctor** `setPaused(packet.paused)`
- **method** `void setPlayerRef(@Nonnull PlayerRef playerRef, @Nonnull Player playerComponent)`  
  _public_
- **ctor** `setPublicAddresses(publicAddresses)`
- **ctor** `setServerDisconnectReason(message)`
- **ctor** `super(channel, protocolVersion)`
- **ctor** `updateAccess(packet.access)`
- **method** `new Vector3d(targetBlock.x + 0.5D, targetBlock.y + 0.5D, targetBlock.z + 0.5D)`
- **method** `new Vector3i(packet.position.x, packet.position.y, packet.position.z)`

