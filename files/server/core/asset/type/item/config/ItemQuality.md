# server/core/asset/type/item/config/ItemQuality.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/item/config/ItemQuality.java`

## Types

### class `ItemQuality`

```java
public class ItemQuality implements JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, ItemQuality>>, NetworkSerializable<ItemQuality> /* */
```

#### Fields

- `ItemQuality>> ASSET_STORE`
- `return ASSET_STORE`
- `String blockSlotTexture`  
  _protected_
- `ItemQuality cached`
- `return cached`
- `SoftReference<ItemQuality> cachedPacket`  
  _transient_
- `ItemQuality> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `String DEFAULT_ID`  
  _final_
- `int DEFAULT_INDEX`  
  _final_
- `ItemQuality DEFAULT_ITEM_QUALITY`  
  _final_
- `boolean hideFromSearch`  
  _protected_
- `String id`  
  _protected_
- `ItemEntityConfig itemEntityConfig`  
  _protected_
- `String itemTooltipArrowTexture`  
  _protected_
- `String itemTooltipTexture`  
  _protected_
- `String localizationKey`  
  _protected_
- `ItemQuality packet`
- `return packet`
- `int qualityValue`  
  _protected_
- `boolean renderSpecialSlot`  
  _protected_
- `String slotTexture`  
  _protected_
- `String specialSlotTexture`  
  _protected_
- `Color textColor`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_
- `boolean visibleQualityLabel`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `get()`
- **method** `ItemQuality> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `ItemQuality>> getAssetStore()`
- **ctor** `getAssetStore(ItemQuality.class)`
- **method** `String getBlockSlotTexture()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `ItemEntityConfig getItemEntityConfig()`  
  _public_
- **method** `String getItemTooltipArrowTexture()`  
  _public_
- **method** `String getItemTooltipTexture()`  
  _public_
- **method** `String getLocalizationKey()`  
  _public_
- **method** `int getQualityValue()`  
  _public_
- **method** `String getSlotTexture()`  
  _public_
- **method** `String getSpecialSlotTexture()`  
  _public_
- **method** `Color getTextColor()`  
  _public_
- **method** `boolean isHiddenFromSearch()`  
  _public_
- **method** `boolean isRenderSpecialSlot()`  
  _public_
- **method** `boolean isVisibleQualityLabel()`  
  _public_
- **method** `public ItemQuality(String id, int qualityValue, String itemTooltipTexture, String itemTooltipArrowTexture, String slotTexture, String blockSlotTexture, String specialSlotTexture, Color textColor, String localizationKey, boolean visibleQualityLabel, boolean renderSpecialSlot, boolean hideFromSearch, ItemEntityConfig itemEntityConfig)`
- **method** `public ItemQuality(@Nonnull String id)`
- **method** `new ItemQuality()`
- **method** `protected ItemQuality()`
- **method** `ItemQuality toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

