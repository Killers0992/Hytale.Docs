# builtin/hytalegenerator/assets/density/SwitchDensityAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/density/SwitchDensityAsset.java`

## Types

### class `SwitchDensityAsset`

```java
public class SwitchDensityAsset extends DensityAsset /* */
```

#### Fields

- `String caseState`  
  _private_
- `BuilderCodec<SwitchDensityAsset> CODEC`  
  _final_
- `SwitchCaseAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `String DEFAULT_STATE`  
  _final_
- `int DEFAULT_STATE_HASH`  
  _final_
- `DensityAsset densityAsset`  
  _private_
- `Density densityNode`
- `ArrayList<Density> densityNodes`
- `int i`
- `String id`  
  _private_
- `int stateHash`
- `String stringState`
- `SwitchCaseAsset[] switchCaseAssets`  
  _private_
- `ArrayList<Integer> switchStates`

#### Methods / Constructors

- **ctor** `add(densityNode)`
- **ctor** `build()`
- **method** `Density build(@Nonnull DensityAsset.Argument argument)`  
  _public_
- **ctor** `build(argument)`
- **ctor** `build()`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **ctor** `cleanUpInputs()`
- **method** `new ConstantValueDensity(0.0D)`
- **ctor** `for(int i = 0; i < this.switchCaseAssets.length; i++)`
- **ctor** `for(SwitchCaseAsset switchCaseAsset : this.switchCaseAssets)`
- **ctor** `getHashFromState(stringState)`
- **method** `int getHashFromState(String state)`  
  _static_
- **method** `String getId()`  
  _public_
- **ctor** `hash(new Object[] { state })`
- **method** `new SwitchDensity(densityNodes, switchStates)`

### class `SwitchCaseAsset`

```java
static class SwitchCaseAsset implements Cleanable, JsonAssetWithMap<String, DefaultAssetMap<String, SwitchCaseAsset>> /* */
```

#### Fields

- `String caseState`  
  _private_
- `SwitchCaseAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `DensityAsset densityAsset`  
  _private_
- `String id`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **method** `String getId()`  
  _public_

