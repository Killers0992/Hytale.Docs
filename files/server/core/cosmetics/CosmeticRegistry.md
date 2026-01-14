# server/core/cosmetics/CosmeticRegistry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/cosmetics/CosmeticRegistry.java`

## Types

### class `CosmeticRegistry`

```java
public class CosmeticRegistry
```

#### Fields

- `Path assetsDirectory`
- `PlayerSkinPart> bodyCharacteristics`
- `BsonArray bsonArray`
- `PlayerSkinPart> capes`
- `BsonDocument doc`
- `PlayerSkinPart> earAccessory`
- `PlayerSkinPart> ears`
- `Emote> emotes`
- `PlayerSkinPart> eyebrows`
- `PlayerSkinTintColor> eyeColors`
- `PlayerSkinPart> eyes`
- `PlayerSkinPart> faceAccessory`
- `PlayerSkinPart> faces`
- `PlayerSkinPart> facialHair`
- `PlayerSkinPart> gloves`
- `PlayerSkinGradientSet> gradientSets`
- `PlayerSkinPart> haircuts`
- `PlayerSkinPart> headAccessory`
- `String MODEL`  
  _final_
- `PlayerSkinPart> mouths`
- `Object2ObjectOpenHashMap object2ObjectOpenHashMap`
- `PlayerSkinPart> overpants`
- `PlayerSkinPart> overtops`
- `PlayerSkinPart> pants`
- `Path path`
- `PlayerSkinPart> shoes`
- `String SKIN_GRADIENTSET_ID`  
  _final_
- `PlayerSkinPart> skinFeatures`
- `PlayerSkinPart> undertops`
- `PlayerSkinPart> underwear`

#### Methods / Constructors

- **ctor** `asDocument()`
- **ctor** `catch(IOException e)`
- **method** `public CosmeticRegistry(@Nonnull AssetPack pack)`
- **ctor** `for(BsonValue bsonValue : bsonArray)`
- **method** `PlayerSkinPart> getBodyCharacteristics()`
- **method** `?> getByType(@Nonnull CosmeticType type)`
- **method** `PlayerSkinPart> getCapes()`
- **method** `PlayerSkinPart> getEarAccessories()`
- **method** `PlayerSkinPart> getEars()`
- **method** `Emote> getEmotes()`
- **method** `PlayerSkinPart> getEyebrows()`
- **method** `PlayerSkinTintColor> getEyeColors()`
- **method** `PlayerSkinPart> getEyes()`
- **method** `PlayerSkinPart> getFaceAccessories()`
- **method** `PlayerSkinPart> getFaces()`
- **method** `PlayerSkinPart> getFacialHairs()`
- **method** `PlayerSkinPart> getGloves()`
- **method** `PlayerSkinGradientSet> getGradientSets()`
- **method** `PlayerSkinPart> getHaircuts()`
- **method** `PlayerSkinPart> getHeadAccessories()`
- **method** `PlayerSkinPart> getMouths()`
- **method** `PlayerSkinPart> getOverpants()`
- **method** `PlayerSkinPart> getOvertops()`
- **method** `PlayerSkinPart> getPants()`
- **ctor** `getRoot()`
- **method** `PlayerSkinPart> getShoes()`
- **method** `PlayerSkinPart> getSkinFeatures()`
- **ctor** `getSkinFeatures()`
- **method** `PlayerSkinPart> getUndertops()`
- **method** `PlayerSkinPart> getUnderwear()`
- **ctor** `load(assetsDirectory, "Emotes.json", Emote::new)`
- **ctor** `load(assetsDirectory, "EyeColors.json", PlayerSkinTintColor::new)`
- **ctor** `load(assetsDirectory, "GradientSets.json", PlayerSkinGradientSet::new)`
- **ctor** `load(assetsDirectory, "BodyCharacteristics.json", PlayerSkinPart::new)`
- **ctor** `load(assetsDirectory, "Underwear.json", PlayerSkinPart::new)`
- **ctor** `load(assetsDirectory, "Eyes.json", PlayerSkinPart::new)`
- **ctor** `load(assetsDirectory, "Faces.json", PlayerSkinPart::new)`
- **ctor** `load(assetsDirectory, "Eyebrows.json", PlayerSkinPart::new)`
- **ctor** `load(assetsDirectory, "Ears.json", PlayerSkinPart::new)`
- **ctor** `load(assetsDirectory, "Mouths.json", PlayerSkinPart::new)`
- **ctor** `load(assetsDirectory, "FacialHair.json", PlayerSkinPart::new)`
- **ctor** `load(assetsDirectory, "Pants.json", PlayerSkinPart::new)`
- **ctor** `load(assetsDirectory, "Overpants.json", PlayerSkinPart::new)`
- **ctor** `load(assetsDirectory, "Undertops.json", PlayerSkinPart::new)`
- **ctor** `load(assetsDirectory, "Overtops.json", PlayerSkinPart::new)`
- **ctor** `load(assetsDirectory, "Haircuts.json", PlayerSkinPart::new)`
- **ctor** `load(assetsDirectory, "Shoes.json", PlayerSkinPart::new)`
- **ctor** `load(assetsDirectory, "HeadAccessory.json", PlayerSkinPart::new)`
- **ctor** `load(assetsDirectory, "FaceAccessory.json", PlayerSkinPart::new)`
- **ctor** `load(assetsDirectory, "EarAccessory.json", PlayerSkinPart::new)`
- **ctor** `load(assetsDirectory, "Gloves.json", PlayerSkinPart::new)`
- **ctor** `load(assetsDirectory, "Capes.json", PlayerSkinPart::new)`
- **ctor** `load(assetsDirectory, "SkinFeatures.json", PlayerSkinPart::new)`
- **method** `T> load(@Nonnull Path assetsDirectory, @Nonnull String file, @Nonnull Function<BsonDocument, T> func)`
- **method** `new MatchException(null, null)`
- **method** `new Object2ObjectOpenHashMap()`
- **ctor** `printStackTrace()`
- **ctor** `resolve(file)`
- **ctor** `switch(type)`

