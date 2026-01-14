# server/core/asset/type/fluid/Fluid.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/fluid/Fluid.java`

## Types

### class `Fluid`

```java
public class Fluid implements JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, Fluid>>, NetworkSerializable<Fluid> /* */
```

#### Fields

- `Fluid>> ASSET_STORE`
- `return ASSET_STORE`
- `String blockParticleSetId`  
  _public_
- `String blockSoundSetId`  
  _protected_
- `int blockSoundSetIndex`  
  _transient_
- `String blockTypeStr`  
  _public_
- `Fluid> CODEC`
- `int damageToEntities`  
  _protected_
- `AssetExtraInfo.Data data`  
  _protected_
- `ShaderType[] DEFAULT_SHADER_EFFECTS`  
  _final_
- `ShaderType[] effect`  
  _private_
- `Fluid EMPTY`  
  _final_
- `int EMPTY_ID`  
  _final_
- `String EMPTY_KEY`  
  _final_
- `String fluid`
- `Fluid fluid`
- `return fluid`
- `String fluidFXId`  
  _private_
- `int fluidFXIndex`  
  _transient_
- `int fluidId`
- `return fluidId`
- `int fluidId`
- `int fluidId`
- `int fluidId`  
  _public_
- `byte fluidLevel`
- `byte fluidLevel`
- `byte fluidLevel`  
  _public_
- `int fluidLevelEnd`
- `int fluidLevelEnd`
- `int fluidLevelStart`
- `int fluidLevelStart`
- `String fluidLevelStr`
- `String fluidLevelStr`
- `String fluidName`
- `int fluidNameEnd`
- `int fluidPos`
- `int i`
- `String id`  
  _protected_
- `int index`
- `String> interactions`
- `boolean isTrigger`  
  _transient_
- `String key`
- `ToIntFunction<ByteBuf> KEY_DESERIALIZER`  
  _final_
- `ISectionPalette.KeySerializer KEY_SERIALIZER`  
  _final_
- `ColorLight light`  
  _protected_
- `int maxFluidLevel`  
  _private_
- `String newFluidName`
- `return null`
- `return null`
- `Opacity opacity`  
  _private_
- `Fluid packet`
- `return packet`
- `Color particleColor`  
  _protected_
- `boolean requiresAlphaBlending`  
  _private_
- `IntSet tags`
- `BlockTextures[] texturePackets`
- `BlockTypeTextures[] textures`  
  _private_
- `return this`
- `FluidTicker ticker`  
  _private_
- `int totalWeight`
- `boolean unknown`  
  _protected_
- `Fluid UNKNOWN`  
  _final_
- `BlockTextures[] UNKNOWN_BLOCK_TEXTURES`  
  _final_
- `int UNKNOWN_ID`  
  _final_
- `String UNKNOWN_TEXTURE`  
  _final_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `clone(key)`
- **method** `Fluid clone(String newKey)`  
  _public_
- **method** `new ConversionResult(blockTypeStr, fluidId, fluidLevel)`
- **method** `new ConversionResult(null, fluidId, fluidLevel)`
- **method** `public ConversionResult(String blockTypeStr, int fluidId, byte fluidLevel)`
- **method** `ConversionResult convertBlockToFluid(@Nonnull String blockTypeStr)`  
  _static_
- **method** `String convertLegacyName(@Nonnull String fluidName, byte level)`  
  _static_
- **ctor** `convertLegacyName(fluidName, fluidLevel)`
- **ctor** `convertLegacyName(blockTypeStr, fluidLevel)`
- **ctor** `emptyMap()`
- **method** `new Fluid("Unknown")`
- **method** `public Fluid(String id)`
- **method** `public Fluid(@Nonnull Fluid other)`
- **method** `new Fluid(this)`
- **method** `new Fluid()`
- **method** `public Fluid()`
- **ctor** `for(BlockTypeTextures texture : this.textures)`
- **ctor** `for(int i = 0; i < this.textures.length; i++)`
- **method** `Fluid> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `Fluid>> getAssetStore()`
- **ctor** `getAssetStore(Fluid.class)`
- **method** `int getDamageToEntities()`  
  _public_
- **method** `AssetExtraInfo.Data getData()`  
  _public_
- **ctor** `getExpandedTagIndexes()`
- **method** `String getFluidFXId()`  
  _public_
- **method** `int getFluidFXIndex()`  
  _public_
- **method** `return getFluidIdOrUnknown(fluid, "Failed to find fluid '%s' in chunk section!", new Object[] { fluid })`
- **method** `int getFluidIdOrUnknown(String key, String message, Object... params)`  
  _static_
- **method** `int getFluidIdOrUnknown(@Nonnull IndexedLookupTableAssetMap<String, Fluid> assetMap, String key, String message, Object... params)`  
  _static_
- **ctor** `getFluidIdOrUnknown(fluidName, "Failed to find fluid '%s'", new Object[] { fluidName })`
- **ctor** `getFluidIdOrUnknown(newFluidName, "Failed to find fluid '%s'", new Object[] { newFluidName })`
- **ctor** `getId()`
- **method** `String getId()`  
  _public_
- **ctor** `getIndex(this.fluidFXId)`
- **ctor** `getIndex(this.blockSoundSetId)`
- **ctor** `getIndex(key)`
- **ctor** `getIndex(key)`
- **method** `String> getInteractions()`
- **method** `ColorLight getLight()`  
  _public_
- **method** `int getMaxFluidLevel()`  
  _public_
- **method** `Color getParticleColor()`  
  _public_
- **method** `FluidTicker getTicker()`  
  _public_
- **method** `Fluid getUnknownFor(String key)`  
  _static_
- **ctor** `if(fluidId == Integer.MIN_VALUE)`
- **ctor** `if(this.effect != null && this.effect.length > 0)`
- **ctor** `if(this.textures != null && this.textures.length > 0)`
- **ctor** `if(this.data != null)`
- **ctor** `if(tags != null)`
- **ctor** `if(fluidPos != -1)`
- **ctor** `if(fluidNameEnd != -1)`
- **ctor** `if(fluidLevelStart != -1)`
- **ctor** `if(fluidLevelEnd != -1)`
- **ctor** `if(fluidLevelStart != -1)`
- **ctor** `if(fluidLevelEnd != -1)`
- **method** `new IllegalArgumentException("Unknown key! " + key)`
- **ctor** `indexOf("|Fluid=")`
- **ctor** `indexOf('|', fluidPos + 2)`
- **ctor** `indexOf("|FluidLevel=")`
- **ctor** `indexOf('|', fluidLevelStart + 2)`
- **ctor** `indexOf("|FluidLevel=")`
- **ctor** `indexOf('|', fluidLevelStart + 2)`
- **method** `boolean isTrigger()`  
  _public_
- **method** `boolean isUnknown()`  
  _public_
- **ctor** `logVarargs(message, params)`
- **ctor** `parseByte(fluidLevelStr)`
- **ctor** `parseByte(fluidLevelStr)`
- **ctor** `processConfig()`
- **method** `void processConfig()`  
  _protected_
- **ctor** `readUTF(byteBuf)`
- **ctor** `substring(0, fluidPos)`
- **ctor** `substring(0, fluidPos)`
- **ctor** `substring(0, fluidLevelStart)`
- **ctor** `substring(0, fluidLevelStart)`
- **ctor** `substring(0, fluidLevelStart)`
- **ctor** `substring(0, fluidLevelStart)`
- **ctor** `switch(fluidName)`
- **ctor** `toIntArray()`
- **method** `Fluid toPacket()`  
  _public_
- **ctor** `toPacket(totalWeight)`
- **ctor** `writeUTF(buf, key)`

### class `ConversionResult`

```java
static class ConversionResult
```

#### Fields

- `String blockTypeStr`  
  _public_
- `int fluidId`  
  _public_
- `byte fluidLevel`  
  _public_

#### Methods / Constructors

- **method** `public ConversionResult(String blockTypeStr, int fluidId, byte fluidLevel)`

