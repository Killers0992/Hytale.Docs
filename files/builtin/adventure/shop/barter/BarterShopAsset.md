# builtin/adventure/shop/barter/BarterShopAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/shop/barter/BarterShopAsset.java`

## Types

### class `BarterShopAsset`

```java
public class BarterShopAsset implements JsonAssetWithMap<String, DefaultAssetMap<String, BarterShopAsset>> /* */
```

#### Fields

- `BarterShopAsset>> ASSET_STORE`
- `return ASSET_STORE`
- `BarterShopAsset> CODEC`
- `int DEFAULT_RESTOCK_HOUR`  
  _final_
- `String displayNameKey`  
  _protected_
- `AssetExtraInfo.Data extraData`  
  _protected_
- `String id`  
  _protected_
- `RefreshInterval refreshInterval`  
  _protected_
- `Integer restockHour`  
  _protected_
- `BarterTrade[] trades`  
  _protected_
- `TradeSlot[] tradeSlots`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **method** `public BarterShopAsset(String id, String displayNameKey, RefreshInterval refreshInterval, BarterTrade[] trades, TradeSlot[] tradeSlots, @Nullable Integer restockHour)`
- **method** `protected BarterShopAsset()`
- **ctor** `build()`
- **method** `BarterShopAsset> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `BarterShopAsset>> getAssetStore()`
- **ctor** `getAssetStore(BarterShopAsset.class)`
- **method** `String getDisplayNameKey()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `RefreshInterval getRefreshInterval()`  
  _public_
- **method** `int getRestockHour()`  
  _public_
- **method** `BarterTrade[] getTrades()`  
  _public_
- **method** `TradeSlot[] getTradeSlots()`  
  _public_
- **method** `boolean hasTradeSlots()`  
  _public_
- **ctor** `return(this.tradeSlots != null && this.tradeSlots.length > 0)`
- **method** `String toString()`  
  _public_

