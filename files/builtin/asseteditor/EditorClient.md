# builtin/asseteditor/EditorClient.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/asseteditor/EditorClient.java`

## Types

### class `EditorClient`

```java
public class EditorClient implements PermissionHolder /* */
```

#### Fields

- `PlayerAuthentication auth`  
  _final_
- `String language`  
  _private_
- `FormattedMessage msg`
- `FormattedMessage msg`
- `FormattedMessage msg`
- `PacketHandler packetHandler`  
  _final_
- `String username`  
  _final_
- `UUID uuid`  
  _final_

#### Methods / Constructors

- **method** `public EditorClient(String language, @Nonnull PlayerAuthentication auth, PacketHandler packetHandler)`
- **method** `public EditorClient(String language, UUID uuid, String username, PacketHandler packetHandler)`
- **method** `public EditorClient(@Nonnull PlayerRef playerRef)`
- **method** `PlayerAuthentication getAuth()`  
  _public_
- **ctor** `getFormattedMessage()`
- **ctor** `getFormattedMessage()`
- **ctor** `getLanguage()`
- **method** `String getLanguage()`  
  _public_
- **ctor** `getPacketHandler()`
- **method** `PacketHandler getPacketHandler()`  
  _public_
- **ctor** `getPlayer(this.uuid)`
- **ctor** `getUsername()`
- **ctor** `getUsername()`
- **method** `String getUsername()`  
  _public_
- **ctor** `getUuid()`
- **ctor** `getUuid()`
- **method** `UUID getUuid()`  
  _public_
- **method** `boolean hasPermission(@Nonnull String id)`  
  _public_
- **ctor** `hasPermission(this.uuid, id)`
- **method** `boolean hasPermission(@Nonnull String id, boolean def)`  
  _public_
- **ctor** `hasPermission(this.uuid, id, def)`
- **method** `void sendFailureReply(int token, @Nonnull Message message)`  
  _public_
- **method** `void sendPopupNotification(AssetEditorPopupNotificationType type, @Nonnull Message message)`  
  _public_
- **method** `void sendSuccessReply(int token)`  
  _public_
- **ctor** `sendSuccessReply(token, null)`
- **method** `void sendSuccessReply(int token, @Nullable Message message)`  
  _public_
- **method** `void setLanguage(String language)`  
  _public_
- **method** `PlayerRef tryGetPlayer()`  
  _public_

