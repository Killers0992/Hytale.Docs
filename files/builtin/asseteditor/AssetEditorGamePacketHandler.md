# builtin/asseteditor/AssetEditorGamePacketHandler.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/asseteditor/AssetEditorGamePacketHandler.java`

## Types

### class `AssetEditorGamePacketHandler`

```java
public class AssetEditorGamePacketHandler implements SubPacketHandler
```

#### Fields

- `return false`
- `HytaleLogger LOGGER`  
  _final_
- `EditorClient mockClient`
- `IPacketHandler packetHandler`  
  _final_
- `Player playerComponent`
- `Player playerComponent`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `return true`
- `World world`
- `World world`

#### Methods / Constructors

- **method** `public AssetEditorGamePacketHandler(IPacketHandler packetHandler)`
- **method** `new EditorClient(playerRef)`
- **ctor** `forEnclosingClass()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **method** `void handle(AssetEditorInitialize packet)`  
  _public_
- **method** `void handle(@Nonnull AssetEditorUpdateJsonAsset packet)`  
  _public_
- **ctor** `if(shouldShowDenialMessage)`
- **method** `boolean lacksPermission(@Nonnull Player player, boolean shouldShowDenialMessage)`  
  _private_
- **method** `void registerHandlers()`  
  _public_
- **ctor** `registerNoOpHandlers(new int[] { 302 })`
- **ctor** `registerNoOpHandlers(new int[] { 325 })`
- **method** `new RuntimeException("Unable to process AssetEditorInitialize packet. Player ref is invalid!")`
- **method** `new RuntimeException("Unable to process AssetEditorUpdateJsonAsset packet. Player ref is invalid!")`
- **ctor** `sendMessage(Messages.USAGE_DENIED_MESSAGE)`

