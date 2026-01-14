# server/core/cosmetics/CosmeticsModule.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/cosmetics/CosmeticsModule.java`

## Types

### class `CosmeticsModule`

```java
public class CosmeticsModule extends JavaPlugin
```

#### Fields

- `PlayerSkinPart[] arr`
- `PlayerSkinPart baseHaircutPart`
- `String bodyCharacteristic`
- `String colorId`
- `String[] colors`
- `String earAccessory`
- `String ears`
- `String eyebrows`
- `String eyes`
- `String face`
- `String faceAccessory`
- `String facialHair`
- `return false`
- `return false`
- `return false`
- `String gloves`
- `String haircut`
- `String haircutAssetId`
- `String haircutAssetTextureId`
- `PlayerSkinPart haircutPart`
- `PlayerSkinPart> haircuts`
- `String headAccessory`
- `String headAccessoryAssetId`
- `PlayerSkinPart headAccessoryPart`
- `int i`
- `String[] idParts`
- `String[] idParts`
- `CosmeticsModule INSTANCE`  
  _static_
- `return INSTANCE`
- `PluginManifest MANIFEST`  
  _final_
- `ModelAsset modelAsset`
- `String mouth`
- `return null`
- `return null`
- `String overpants`
- `String overtop`
- `String pants`
- `PlayerSkinPart part`
- `CosmeticRegistry registry`  
  _private_
- `String shoes`
- `PlayerSkin skin`
- `PlayerSkin skin`
- `String skinFeature`
- `PlayerSkinPart skinPart`
- `PlayerSkinPartTexture> textures`
- `return true`
- `return true`
- `String undertop`
- `String underwear`
- `String variantId`
- `String variantId`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `catch(InvalidSkinException e)`
- **ctor** `catch(InvalidSkinException e)`
- **ctor** `containsKey(textureId)`
- **ctor** `containsKey(textureId)`
- **method** `public CosmeticsModule(@Nonnull JavaPluginInit init)`
- **ctor** `createModel(skin)`
- **method** `Model createModel(@Nonnull PlayerSkin skin)`  
  _public_
- **method** `return createModel(skin, 1.0F)`
- **method** `Model createModel(@Nonnull PlayerSkin skin, float scale)`  
  _public_
- **method** `Model createRandomModel(@Nonnull Random random)`  
  _public_
- **ctor** `createScaledModel(modelAsset, scale, null)`
- **ctor** `for(int i = 0; i < 10; i++)`
- **ctor** `generateRandomSkin(random)`
- **method** `PlayerSkin generateRandomSkin(@Nonnull Random random)`  
  _public_
- **ctor** `get(idParts[0])`
- **ctor** `get(headAccessoryAssetId)`
- **ctor** `get(haircutAssetId)`
- **method** `CosmeticsModule get()`  
  _static_
- **ctor** `getAsset("Player")`
- **ctor** `getHaircuts()`
- **ctor** `getId()`
- **ctor** `getId()`
- **method** `CosmeticRegistry getRegistry()`  
  _public_
- **ctor** `getTextures()`
- **ctor** `getTextures()`
- **ctor** `if(headAccessoryId != null)`
- **ctor** `if(headAccessoryPart != null)`
- **ctor** `if(textures != null)`
- **method** `new InvalidSkinException("Skin can't be null!")`
- **method** `new InvalidSkinException("Invalid face attachment!")`
- **method** `new InvalidSkinException("Invalid ears attachment!")`
- **method** `new InvalidSkinException("Invalid mouth attachment!")`
- **method** `new InvalidSkinException("Invalid body characteristic!")`
- **method** `new InvalidSkinException("Invalid underwear attachment!")`
- **method** `new InvalidSkinException("Invalid eye attachment!")`
- **method** `new InvalidSkinException("Invalid skin feature attachment!")`
- **method** `new InvalidSkinException("Invalid eye brows attachment!")`
- **method** `new InvalidSkinException("Invalid pants attachment!")`
- **method** `new InvalidSkinException("Invalid overpants attachment!")`
- **method** `new InvalidSkinException("Invalid shoes attachment!")`
- **method** `new InvalidSkinException("Invalid under top attachment!")`
- **method** `new InvalidSkinException("Invalid over top attachment!")`
- **method** `new InvalidSkinException("Invalid gloves attachment!")`
- **method** `new InvalidSkinException("Invalid head accessory attachment!")`
- **method** `new InvalidSkinException("Invalid face accessory attachment!")`
- **method** `new InvalidSkinException("Invalid ear accessory attachment!")`
- **method** `new InvalidSkinException("Invalid haircut attachment!")`
- **method** `new InvalidSkinException("Invalid facial accessory attachment!")`
- **method** `new InvalidSkinException("Invalid capes attachment!")`
- **method** `public InvalidSkinException(String message)`
- **method** `boolean isValidAttachment(@Nonnull Map<String, PlayerSkinPart> map, String id)`  
  _private_
- **method** `return isValidAttachment(map, id, false)`
- **method** `boolean isValidAttachment(@Nonnull Map<String, PlayerSkinPart> map, @Nullable String id, boolean required)`  
  _private_
- **method** `return isValidAttachment(haircuts, haircutId)`
- **method** `return isValidAttachment(haircuts, haircutId)`
- **method** `boolean isValidHaircutAttachment(@Nullable String haircutId, @Nullable String headAccessoryId)`  
  _private_
- **method** `boolean isValidTexture(@Nonnull PlayerSkinPart part, String variantId, String textureId)`  
  _private_
- **method** `return isValidTexture(skinPart, variantId, idParts[1])`
- **ctor** `log("Was passed an invalid skin %s", skin)`
- **method** `new PlayerSkin(bodyCharacteristic, underwear, face, eyes, ears, mouth, facialHair, haircut, eyebrows, pants, overpants, undertop, overtop, shoes, headAccessory, faceAccessory, earAccessory, skinFeature, gloves, null)`
- **method** `String randomSkinPart(@Nonnull Map<String, PlayerSkinPart> map, @Nonnull Random random)`  
  _private_
- **method** `return randomSkinPart(map, false, random)`
- **method** `String randomSkinPart(@Nonnull Map<String, PlayerSkinPart> map, boolean required, @Nonnull Random random)`  
  _private_
- **method** `return randomSkinPart(map, required, true, random)`
- **method** `String randomSkinPart(@Nonnull Map<String, PlayerSkinPart> map, boolean required, boolean color, @Nonnull Random random)`  
  _private_
- **method** `void setup()`  
  _protected_
- **ctor** `split("\\.")`
- **ctor** `split("\\.")`
- **ctor** `split("\\.")`
- **ctor** `super(init)`
- **ctor** `super(message)`
- **ctor** `toArray(x$0 -> new PlayerSkinPart[x$0])`
- **ctor** `toArray(x$0 -> new String[x$0])`
- **method** `void validateGeneratedSkin(@Nonnull LoadAssetEvent eventType)`  
  _private_
- **ctor** `validateSkin(skin)`
- **ctor** `validateSkin(skin)`
- **method** `void validateSkin(@Nonnull PlayerSkin skin)`  
  _public_

### class `InvalidSkinException`

```java
static class InvalidSkinException extends Exception
```

#### Methods / Constructors

- **method** `public InvalidSkinException(String message)`
- **ctor** `super(message)`

