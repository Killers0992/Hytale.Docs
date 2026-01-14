# builtin/asseteditor/AssetEditorPacketHandler.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/asseteditor/AssetEditorPacketHandler.java`

## Types

### class `AssetEditorPacketHandler`

```java
public class AssetEditorPacketHandler extends GenericPacketHandler /* */
```

#### Fields

- `StringBuilder assets`
- `AssetEditorActivateButtonEvent> dispatch`
- `AssetEditorUpdateWeatherPreviewLockEvent> dispatch`
- `EditorClient editorClient`  
  _final_
- `return false`
- `return false`
- `return false`
- `HytaleLogger LOGGER`  
  _final_
- `ObjectArrayList<AssetPath> objectArrayList`
- `PlayerRef player`
- `return true`
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `append(", ")`
- **method** `public AssetEditorPacketHandler(@Nonnull Channel channel, @Nonnull ProtocolVersion protocolVersion, String language, @Nonnull PlayerAuthentication auth)`
- **method** `public AssetEditorPacketHandler(@Nonnull Channel channel, @Nonnull ProtocolVersion protocolVersion, String language, UUID uuid, String username)`
- **method** `public AssetEditorPacketHandler(@Nonnull Channel channel, @Nonnull ProtocolVersion protocolVersion, String language, UUID uuid, String username, byte[] referralData, HostAddress referralSource)`
- **ctor** `close()`
- **method** `void closed(ChannelHandlerContext ctx)`  
  _public_
- **ctor** `dispatchFor(AssetEditorActivateButtonEvent.class, packet.buttonId)`
- **ctor** `dispatchFor(AssetEditorUpdateWeatherPreviewLockEvent.class)`
- **ctor** `for(AssetPath assetPath : packet.paths)`
- **ctor** `for(AssetPath assetPath : packet.paths)`
- **ctor** `forEnclosingClass()`
- **method** `EditorClient getEditorClient()`  
  _public_
- **method** `String getIdentifier()`  
  _public_
- **method** `void handle(@Nonnull AssetEditorSubscribeModifiedAssetsChanges packet)`  
  _public_
- **method** `void handle(@Nonnull AssetEditorUndoChanges packet)`  
  _public_
- **method** `void handle(@Nonnull AssetEditorRedoChanges packet)`  
  _public_
- **method** `void handle(AssetEditorFetchLastModifiedAssets packet)`  
  _public_
- **method** `void handle(@Nonnull AssetEditorExportAssets packet)`  
  _public_
- **method** `void handle(@Nonnull AssetEditorCreateAsset packet)`  
  _public_
- **method** `void handle(@Nonnull AssetEditorFetchAsset packet)`  
  _public_
- **method** `void handle(@Nonnull AssetEditorFetchJsonAssetWithParents packet)`  
  _public_
- **method** `void handle(@Nonnull AssetEditorRequestChildrenList packet)`  
  _public_
- **method** `void handle(@Nonnull AssetEditorUpdateAsset packet)`  
  _public_
- **method** `void handle(@Nonnull AssetEditorUpdateJsonAsset packet)`  
  _public_
- **method** `void handle(@Nonnull AssetEditorFetchAutoCompleteData packet)`  
  _public_
- **method** `void handle(@Nonnull AssetEditorRenameAsset packet)`  
  _public_
- **method** `void handle(@Nonnull AssetEditorDeleteAsset packet)`  
  _public_
- **method** `void handle(@Nonnull AssetEditorActivateButton packet)`  
  _public_
- **method** `void handle(@Nonnull AssetEditorRequestDataset packet)`  
  _public_
- **method** `void handle(@Nonnull AssetEditorSelectAsset packet)`  
  _public_
- **method** `void handle(@Nonnull AssetEditorCreateDirectory packet)`  
  _public_
- **method** `void handle(@Nonnull AssetEditorDeleteDirectory packet)`  
  _public_
- **method** `void handle(@Nonnull AssetEditorRenameDirectory packet)`  
  _public_
- **method** `void handle(@Nonnull UpdateLanguage packet)`  
  _public_
- **method** `void handle(@Nonnull AssetEditorSetGameTime packet)`  
  _public_
- **method** `void handle(@Nonnull AssetEditorUpdateWeatherPreviewLock packet)`  
  _public_
- **method** `void handle(@Nonnull AssetEditorUpdateAssetPack packet)`  
  _public_
- **method** `void handle(@Nonnull AssetEditorDeleteAssetPack packet)`  
  _public_
- **method** `void handle(@Nonnull AssetEditorCreateAssetPack packet)`  
  _public_
- **method** `void handle(@Nonnull Disconnect packet)`  
  _public_
- **ctor** `handleCreateAssetPack(this.editorClient, packet.manifest, packet.token)`
- **ctor** `handleDeleteAssetPack(this.editorClient, packet.id)`
- **ctor** `handleEditorClientDisconnected(this.editorClient, this.disconnectReason)`
- **ctor** `handleFetchLastModifiedAssets(this.editorClient)`
- **ctor** `handleInitializeClient(this.editorClient)`
- **ctor** `handleSubscribeToModifiedAssetsChanges(this.editorClient)`
- **ctor** `handleUnsubscribeFromModifiedAssetsChanges(this.editorClient)`
- **ctor** `handleUpdateAssetPack(this.editorClient, packet.id, packet.manifest)`
- **ctor** `if(packet.subscribe)`
- **ctor** `init()`
- **ctor** `init()`
- **method** `void init()`  
  _private_
- **method** `boolean lacksPermission(int token)`  
  _private_
- **method** `boolean lacksPermission()`  
  _private_
- **method** `return lacksPermission("hytale.editor.asset")`
- **method** `boolean lacksPermission(String permissionId)`  
  _private_
- **method** `boolean lacksPermission(int token, String permissionId)`  
  _private_
- **ctor** `log("Tried to request unknown autocomplete dataset for asset editor: %s", packet.dataset)`
- **ctor** `log("Tried to request unknown dataset list for asset editor: %s", packet.name)`
- **method** `new ObjectArrayList()`
- **ctor** `registerHandlers()`
- **method** `void registerHandlers()`  
  _public_
- **ctor** `sendFailureReply(token, Messages.USAGE_DENIED_MESSAGE)`
- **ctor** `sendFailureReply(token, Messages.USAGE_DENIED_MESSAGE)`
- **ctor** `sendPopupNotification(AssetEditorPopupNotificationType.Error, Messages.USAGE_DENIED_MESSAGE)`
- **ctor** `setClientDisconnectType(DisconnectType.Disconnect)`
- **ctor** `setClientDisconnectType(DisconnectType.Crash)`
- **ctor** `setLanguage(packet.language)`
- **method** `new StringBuilder()`
- **ctor** `super(channel, protocolVersion)`
- **ctor** `super(channel, protocolVersion)`
- **ctor** `switch(packet.type)`
- **ctor** `tryGetPlayer()`

