# builtin/adventure/reputation/assets/ReputationRank.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/reputation/assets/ReputationRank.java`

## Types

### class `ReputationRank`

```java
public class ReputationRank implements JsonAssetWithMap<String, DefaultAssetMap<String, ReputationRank>> /* */
```

#### Fields

- `ReputationRank>> ASSET_STORE`
- `return ASSET_STORE`
- `Attitude attitude`  
  _protected_
- `ReputationRank> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `String id`  
  _protected_
- `int maxValue`  
  _protected_
- `int minValue`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **method** `boolean containsValue(int value)`  
  _public_
- **ctor** `fail("Min value must be strictly inferior than the max value")`
- **method** `ReputationRank> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `ReputationRank>> getAssetStore()`
- **ctor** `getAssetStore(ReputationRank.class)`
- **method** `Attitude getAttitude()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `int getMaxValue()`  
  _public_
- **method** `int getMinValue()`  
  _public_
- **method** `public ReputationRank(String id, int minValue, int maxValue, Attitude attitude)`
- **method** `protected ReputationRank()`
- **ctor** `return(value >= this.minValue && value < this.maxValue)`
- **method** `String toString()`  
  _public_

