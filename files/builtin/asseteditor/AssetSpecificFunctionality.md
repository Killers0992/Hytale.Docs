# builtin/asseteditor/AssetSpecificFunctionality.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/asseteditor/AssetSpecificFunctionality.java`

## Types

### class `AssetSpecificFunctionality`

```java
public class AssetSpecificFunctionality
```

#### Fields

- `PlayerPreviewData> activeWeatherPreviewMapping`
- `AssetPath assetPath`
- `Weather>> assetStore`
- `AssetTypeHandler assetType`
- `AssetTypeHandler assetType`
- `AssetTypeHandler assetType`
- `String assetType`
- `BlockType blockType`
- `AssetEditorPreviewCameraSettings camera`
- `ClearEditorTimeOverride CLEAR_EDITOR_TIME_OVERRIDE_PACKET`  
  _final_
- `UpdateEditorWeatherOverride CLEAR_WEATHER_OVERRIDE_PACKET`  
  _final_
- `AssetPath> clientOpenAssetPathMapping`
- `AssetPath> clientOpenAssetPathMapping`
- `AssetPath currentAssetPath`
- `AssetPath currentAssetPath`
- `PlayerPreviewData currentPreviewSettings`
- `PlayerPreviewData currentPreviewSettings`
- `PlayerPreviewData currentPreviewSettings`
- `AssetEditorPreviewCameraSettings DEFAULT_PREVIEW_CAMERA_SETTINGS`  
  _final_
- `AssetIconProperties defaultIconProperties`
- `EditorClient editorClient`
- `EditorClient editorClient`
- `Set<EditorClient> editorClients`
- `String ENVIRONMENT_ASSET_ID`  
  _final_
- `Instant gameTime`
- `AssetIconProperties iconProperties`
- `String id`
- `String id`
- `boolean isWeather`
- `Item item`
- `Item item`
- `String ITEM_ASSET_ID`  
  _final_
- `ItemArmor itemArmor`
- `ItemModule itemModule`
- `boolean keepPreview`  
  _private_
- `String key`
- `String key`
- `String key`
- `String key`
- `String key`
- `Message message`
- `Set<String> messageKeys`
- `Model model`
- `String MODEL_ASSET_ID`  
  _final_
- `ModelAsset modelAsset`
- `ModelAsset modelAsset`
- `Model modelPacket`
- `Model modelPacket`
- `Model modelPacket`
- `Message NO_GAME_CLIENT_MESSAGE`  
  _final_
- `return null`
- `return null`
- `AssetPath openAssetPath`
- `AssetEditorUpdateModelPreview packet`
- `AssetEditorUpdateModelPreview packet`
- `UpdateEditorTimeOverride packet`
- `AssetEditorUpdateModelPreview packet`
- `Model packet`
- `return packet`
- `PacketHandler packetHandler`
- `Path path`
- `Path path`
- `Player player`
- `PlayerRef player`
- `PlayerRef player`
- `PlayerRef player`
- `Player playerComponent`
- `PlayerRef playerRef`
- `return playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `AssetEditorPlugin plugin`
- `String previousAssetType`
- `String query`
- `String query`
- `AssetUpdateQuery.RebuildCache rebuildCache`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `ObjectArrayList<String> results`
- `ObjectArrayList<String> results`
- `Vector3f rotation`
- `AssetEditorUpdateSecondsPerGameDay settingsPacket`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Vector2f translation`
- `Message unknownModelMessage`
- `UUID uuid`
- `boolean wasWeather`
- `String WEATHER_ASSET_ID`  
  _final_
- `Path weatherAssetPath`  
  _private_
- `int weatherIndex`
- `World world`
- `World world`
- `World world`
- `WorldTimeResource worldTimeResource`

#### Methods / Constructors

- **ctor** `add(key)`
- **ctor** `add(group)`
- **method** `new AssetEditorPreviewCameraSettings()`
- **method** `new ClearEditorTimeOverride()`
- **ctor** `convertToModelPacket(item)`
- **method** `Model convertToModelPacket(@Nonnull Item item)`  
  _static_
- **ctor** `createRandomScaleModel(modelAsset)`
- **ctor** `decodeFilePathKey(path)`
- **ctor** `decodeFilePathKey(path)`
- **ctor** `decodeFilePathKey(assetPath)`
- **ctor** `decodeFilePathKey(assetPath)`
- **ctor** `decodeFilePathKey(assetPath)`
- **ctor** `equals(previousAssetType)`
- **ctor** `equals(assetType)`
- **method** `void equipItem(@Nonnull Path assetPath, @Nonnull EditorClient editorClient)`  
  _static_
- **ctor** `for(String key : messageKeys)`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `getArmor()`
- **ctor** `getAsset(key)`
- **ctor** `getAsset(key)`
- **ctor** `getAsset(key)`
- **ctor** `getAsset(key)`
- **ctor** `getAssetFilePath()`
- **ctor** `getAssetStore()`
- **ctor** `getAssetType()`
- **ctor** `getAssetTypeHandlerForPath(path)`
- **ctor** `getAssetTypeHandlerForPath(path)`
- **ctor** `getClientOpenAssetPathMapping()`
- **ctor** `getClientOpenAssetPathMapping()`
- **ctor** `getCustomModelScale()`
- **ctor** `getDefaultItemIconProperties(item)`
- **method** `AssetIconProperties getDefaultItemIconProperties(@Nonnull Item item)`  
  _static_
- **ctor** `getEditorClient()`
- **ctor** `getEditorClient()`
- **ctor** `getEditorClients(uuid)`
- **method** `EventRegistry getEventRegistry()`  
  _static_
- **ctor** `getEventRegistry()`
- **ctor** `getGameTime()`
- **ctor** `getIconProperties()`
- **ctor** `getIndex(key)`
- **ctor** `getModel()`
- **ctor** `getModelPreviewPacketForItem(assetPath, item)`
- **method** `AssetEditorUpdateModelPreview getModelPreviewPacketForItem(@Nonnull AssetPath assetPath, @Nullable Item item)`  
  _static_
- **ctor** `getOpenAssetPath(editorClient)`
- **ctor** `getPacketHandler()`
- **ctor** `getPreviousAssetType()`
- **ctor** `getRebuildCache()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getRotation()`
- **ctor** `getScale()`
- **ctor** `getSimpleName()`
- **ctor** `getSimpleName()`
- **ctor** `getSimpleName()`
- **ctor** `getSimpleName()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getTexture()`
- **ctor** `getTranslation()`
- **ctor** `getUuid()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **method** `void handleWeatherOrEnvironmentSelected(@Nonnull EditorClient editorClient, @Nonnull Path assetPath, boolean isWeather)`  
  _static_
- **method** `void handleWeatherOrEnvironmentUnselected(@Nonnull EditorClient editorClient, @Nonnull Path assetPath, boolean wasWeather)`  
  _static_
- **ctor** `if(playerRef == null)`
- **ctor** `if(item == null)`
- **ctor** `if(itemArmor != null)`
- **ctor** `if(modelAsset == null)`
- **ctor** `if(player != null)`
- **ctor** `if(player != null)`
- **ctor** `if(wasWeather)`
- **ctor** `if(!currentPreviewSettings.keepPreview)`
- **ctor** `if(isWeather)`
- **ctor** `if(modelAsset != null)`
- **ctor** `if(item != null)`
- **ctor** `if(blockType != null)`
- **ctor** `isLocked()`
- **ctor** `keySet()`
- **ctor** `log("Received ItemCategories dataset request but ItemModule is disabled!")`
- **method** `new MatchException(null, null)`
- **method** `new Model()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `void onClientDisconnected(@Nonnull AssetEditorClientDisconnectEvent event)`  
  _static_
- **method** `void onEquipItem(@Nonnull AssetEditorActivateButtonEvent event)`  
  _static_
- **method** `void onItemAssetCreated(@Nonnull AssetEditorAssetCreatedEvent event)`  
  _static_
- **method** `void onItemAssetLoaded(@Nonnull LoadedAssetsEvent<String, Item, ?> event)`  
  _static_
- **method** `void onModelAssetCreated(@Nonnull AssetEditorAssetCreatedEvent event)`  
  _static_
- **method** `void onModelAssetLoaded(@Nonnull LoadedAssetsEvent<String, ModelAsset, ?> event)`  
  _static_
- **method** `void onRequestBlockGroupsDataSet(@Nonnull AssetEditorFetchAutoCompleteDataEvent event)`  
  _static_
- **method** `void onRequestItemCategoriesDataSet(@Nonnull AssetEditorRequestDataSetEvent event)`  
  _static_
- **method** `void onRequestLocalizationKeyDataSet(@Nonnull AssetEditorFetchAutoCompleteDataEvent event)`  
  _static_
- **method** `void onResetModel(@Nonnull AssetEditorActivateButtonEvent event)`  
  _static_
- **method** `void onSelectAsset(@Nonnull AssetEditorSelectAssetEvent event)`  
  _static_
- **method** `void onUpdateWeatherPreviewLockEvent(@Nonnull AssetEditorUpdateWeatherPreviewLockEvent event)`  
  _static_
- **method** `void onUseModel(@Nonnull AssetEditorActivateButtonEvent event)`  
  _static_
- **ctor** `param("model", "Player")`
- **ctor** `param("id", key)`
- **ctor** `path()`
- **ctor** `path()`
- **ctor** `register(LoadedAssetsEvent.class, ModelAsset.class, AssetSpecificFunctionality::onModelAssetLoaded)`
- **ctor** `register(LoadedAssetsEvent.class, Item.class, AssetSpecificFunctionality::onItemAssetLoaded)`
- **ctor** `register(AssetEditorActivateButtonEvent.class, "EquipItem", AssetSpecificFunctionality::onEquipItem)`
- **ctor** `register(AssetEditorActivateButtonEvent.class, "UseModel", AssetSpecificFunctionality::onUseModel)`
- **ctor** `register(AssetEditorActivateButtonEvent.class, "ResetModel", AssetSpecificFunctionality::onResetModel)`
- **ctor** `register(AssetEditorUpdateWeatherPreviewLockEvent.class, AssetSpecificFunctionality::onUpdateWeatherPreviewLockEvent)`
- **ctor** `register(AssetEditorAssetCreatedEvent.class, ITEM_ASSET_ID, AssetSpecificFunctionality::onItemAssetCreated)`
- **ctor** `register(AssetEditorAssetCreatedEvent.class, MODEL_ASSET_ID, AssetSpecificFunctionality::onModelAssetCreated)`
- **ctor** `register(AssetEditorFetchAutoCompleteDataEvent.class, "BlockGroups", AssetSpecificFunctionality::onRequestBlockGroupsDataSet)`
- **ctor** `register(AssetEditorFetchAutoCompleteDataEvent.class, "LocalizationKeys", AssetSpecificFunctionality::onRequestLocalizationKeyDataSet)`
- **ctor** `register(AssetEditorRequestDataSetEvent.class, "ItemCategories", AssetSpecificFunctionality::onRequestItemCategoriesDataSet)`
- **ctor** `registerGlobal(AssetEditorSelectAssetEvent.class, AssetSpecificFunctionality::onSelectAsset)`
- **ctor** `registerGlobal(AssetEditorClientDisconnectEvent.class, AssetSpecificFunctionality::onClientDisconnected)`
- **ctor** `remove(uuid)`
- **ctor** `remove(uuid)`
- **method** `void resetTimeSettings(@Nonnull EditorClient editorClient, @Nonnull PlayerRef playerRef)`  
  _static_
- **ctor** `resetTimeSettings(editorClient, player)`
- **ctor** `resetTimeSettings(editorClient, player)`
- **ctor** `sendPopupNotification(AssetEditorPopupNotificationType.Warning, NO_GAME_CLIENT_MESSAGE)`
- **ctor** `sendPopupNotification(AssetEditorPopupNotificationType.Error, message)`
- **ctor** `sendPopupNotification(AssetEditorPopupNotificationType.Error, unknownModelMessage)`
- **method** `void setup()`  
  _static_
- **ctor** `toLowerCase()`
- **ctor** `toLowerCase()`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `translation("server.assetEditor.messages.noGameClient")`
- **method** `PlayerRef tryGetPlayer(@Nonnull EditorClient editorClient)`  
  _static_
- **ctor** `tryGetPlayer()`
- **ctor** `tryGetPlayer(editorClient)`
- **ctor** `tryGetPlayer(editorClient)`
- **ctor** `tryGetPlayer(editorClient)`
- **ctor** `tryGetPlayer()`
- **ctor** `tryGetPlayer()`
- **ctor** `tryGetPlayer()`
- **method** `new UpdateEditorWeatherOverride(0)`
- **method** `void useModel(@Nonnull Path assetPath, @Nonnull EditorClient editorClient)`  
  _static_
- **method** `new Vector3f(-translation.x, -translation.y, 0.0F)`

### class `PlayerPreviewData`

```java
static class PlayerPreviewData
```

#### Fields

- `boolean keepPreview`  
  _private_
- `Path weatherAssetPath`  
  _private_

