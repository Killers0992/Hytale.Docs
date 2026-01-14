# builtin/hytalegenerator/assets/scanners/ColumnRandomScannerAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/scanners/ColumnRandomScannerAsset.java`

## Types

### class `ColumnRandomScannerAsset`

```java
public class ColumnRandomScannerAsset extends ScannerAsset /* */
```

#### Fields

- `String baseHeight`  
  _private_
- `BiDouble2DoubleFunction baseHeightFunction`
- `SeedBox childSeed`
- `BuilderCodec<ColumnRandomScannerAsset> CODEC`  
  _final_
- `BaseHeightReference heightDataLayer`
- `boolean isRelativeToPosition`  
  _private_
- `int maxY`  
  _private_
- `int minY`  
  _private_
- `int resultCap`  
  _private_
- `String seed`  
  _private_
- `ColumnRandomScanner.Strategy strategy`
- `String strategyName`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Scanner build(@Nonnull ScannerAsset.Argument argument)`  
  _public_
- **ctor** `child(this.seed)`
- **ctor** `getHeightFunction()`
- **ctor** `getLayerWithName(this.baseHeight, BaseHeightReference.class)`
- **ctor** `if(this.isRelativeToPosition)`
- **ctor** `if(heightDataLayer == null)`
- **ctor** `log("Couldn't find height data layer with name \"" + this.baseHeight + "\", defaulting to not using a bed.")`
- **ctor** `noScanner()`
- **ctor** `valueOf(this.strategyName)`

