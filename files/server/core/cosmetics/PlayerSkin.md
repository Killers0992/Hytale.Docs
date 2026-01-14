# server/core/cosmetics/PlayerSkin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/cosmetics/PlayerSkin.java`

## Types

### class `PlayerSkin`

```java
public class PlayerSkin
```

#### Fields

- `String assetId`  
  _final_
- `PlayerSkinPartId bodyCharacteristic`  
  _final_
- `BsonValue bsonValue`
- `PlayerSkinPartId cape`  
  _final_
- `PlayerSkinPartId earAccessory`  
  _final_
- `String ears`  
  _final_
- `PlayerSkinPartId eyebrows`  
  _final_
- `PlayerSkinPartId eyes`  
  _final_
- `String face`  
  _final_
- `PlayerSkinPartId faceAccessory`  
  _final_
- `PlayerSkinPartId facialHair`  
  _final_
- `PlayerSkinPartId gloves`  
  _final_
- `PlayerSkinPartId haircut`  
  _final_
- `PlayerSkinPartId headAccessory`  
  _final_
- `String[] idParts`
- `String mouth`  
  _final_
- `return null`
- `PlayerSkinPartId overpants`  
  _final_
- `PlayerSkinPartId overtop`  
  _final_
- `PlayerSkinPartId pants`  
  _final_
- `PlayerSkinPartId shoes`  
  _final_
- `PlayerSkinPartId skinFeature`  
  _final_
- `String textureId`  
  _final_
- `PlayerSkinPartId undertop`  
  _final_
- `PlayerSkinPartId underwear`  
  _final_
- `String variantId`  
  _final_

#### Methods / Constructors

- **method** `PlayerSkinPartId fromString(@Nonnull String stringId)`  
  _static_
- **ctor** `get(key)`
- **method** `String getAssetId()`  
  _public_
- **method** `PlayerSkinPartId getBodyCharacteristic()`  
  _public_
- **method** `PlayerSkinPartId getCape()`  
  _public_
- **method** `PlayerSkinPartId getEarAccessory()`  
  _public_
- **method** `String getEars()`  
  _public_
- **method** `PlayerSkinPartId getEyebrows()`  
  _public_
- **method** `PlayerSkinPartId getEyes()`  
  _public_
- **method** `String getFace()`  
  _public_
- **method** `PlayerSkinPartId getFaceAccessory()`  
  _public_
- **method** `PlayerSkinPartId getFacialHair()`  
  _public_
- **method** `PlayerSkinPartId getGloves()`  
  _public_
- **method** `PlayerSkinPartId getHaircut()`  
  _public_
- **method** `PlayerSkinPartId getHeadAccessory()`  
  _public_
- **ctor** `getId(doc, "bodyCharacteristic")`
- **ctor** `getId(doc, "underwear")`
- **ctor** `getId(doc, "facialHair")`
- **ctor** `getId(doc, "haircut")`
- **ctor** `getId(doc, "eyebrows")`
- **ctor** `getId(doc, "pants")`
- **ctor** `getId(doc, "overpants")`
- **ctor** `getId(doc, "undertop")`
- **ctor** `getId(doc, "overtop")`
- **ctor** `getId(doc, "shoes")`
- **ctor** `getId(doc, "headAccessory")`
- **ctor** `getId(doc, "faceAccessory")`
- **ctor** `getId(doc, "earAccessory")`
- **ctor** `getId(doc, "skinFeature")`
- **ctor** `getId(doc, "gloves")`
- **ctor** `getId(doc, "cape")`
- **method** `PlayerSkinPartId getId(@Nonnull BsonDocument doc, String key)`  
  _static_
- **method** `String getMouth()`  
  _public_
- **method** `PlayerSkinPartId getOverpants()`  
  _public_
- **method** `PlayerSkinPartId getOvertop()`  
  _public_
- **method** `PlayerSkinPartId getPants()`  
  _public_
- **method** `PlayerSkinPartId getShoes()`  
  _public_
- **method** `PlayerSkinPartId getSkinFeature()`  
  _public_
- **method** `String getTextureId()`  
  _public_
- **method** `PlayerSkinPartId getUndertop()`  
  _public_
- **method** `PlayerSkinPartId getUnderwear()`  
  _public_
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **method** `String getVariantId()`  
  _public_
- **method** `public PlayerSkin(@Nonnull BsonDocument doc)`
- **method** `public PlayerSkin(PlayerSkinPartId bodyCharacteristic, PlayerSkinPartId underwear, String face, String ears, String mouth, PlayerSkinPartId eyes, PlayerSkinPartId facialHair, PlayerSkinPartId haircut, PlayerSkinPartId eyebrows, PlayerSkinPartId pants, PlayerSkinPartId overpants, PlayerSkinPartId undertop, PlayerSkinPartId overtop, PlayerSkinPartId shoes, PlayerSkinPartId headAccessory, PlayerSkinPartId faceAccessory, PlayerSkinPartId earAccessory, PlayerSkinPartId skinFeature, PlayerSkinPartId gloves, PlayerSkinPartId cape)`
- **method** `public PlayerSkin(String bodyCharacteristic, String underwear, String face, String ears, String mouth, @Nullable String eyes, @Nullable String facialHair, @Nullable String haircut, @Nullable String eyebrows, @Nullable String pants, @Nullable String overpants, @Nullable String undertop, @Nullable String overtop, @Nullable String shoes, @Nullable String headAccessory, @Nullable String faceAccessory, @Nullable String earAccessory, @Nullable String skinFeature, @Nullable String gloves, @Nullable String cape)`
- **method** `public PlayerSkinPartId(String assetId, String textureId, String variantId)`
- **ctor** `split("\\.")`
- **method** `String toString()`  
  _public_

### class `PlayerSkinPartId`

```java
static class PlayerSkinPartId
```

#### Fields

- `String assetId`  
  _final_
- `String[] idParts`
- `String textureId`  
  _final_
- `String variantId`  
  _final_

#### Methods / Constructors

- **method** `PlayerSkinPartId fromString(@Nonnull String stringId)`  
  _static_
- **method** `String getAssetId()`  
  _public_
- **method** `String getTextureId()`  
  _public_
- **method** `String getVariantId()`  
  _public_
- **method** `public PlayerSkinPartId(String assetId, String textureId, String variantId)`
- **ctor** `split("\\.")`
- **method** `String toString()`  
  _public_

