# builtin/hytalegenerator/assets/scanners/ColumnLinearScannerAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/scanners/ColumnLinearScannerAsset.java`

## Types

### class `ColumnLinearScannerAsset`

```java
public class ColumnLinearScannerAsset extends ScannerAsset /* */
```

#### Fields

- `String baseHeight`  
  _private_
- `BiDouble2DoubleFunction baseHeightFunction`
- `BuilderCodec<ColumnLinearScannerAsset> CODEC`  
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
- `boolean topDownOrder`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Scanner build(@Nonnull ScannerAsset.Argument argument)`  
  _public_
- **method** `new ColumnLinearScanner(this.minY, this.maxY, this.resultCap, this.topDownOrder, true, null)`
- **method** `new ColumnLinearScanner(this.minY, this.maxY, this.resultCap, this.topDownOrder, false, null)`
- **method** `new ColumnLinearScanner(this.minY, this.maxY, this.resultCap, this.topDownOrder, false, baseHeightFunction)`
- **ctor** `getHeightFunction()`
- **ctor** `getLayerWithName(this.baseHeight, BaseHeightReference.class)`
- **ctor** `if(this.isRelativeToPosition)`
- **ctor** `if(heightDataLayer == null)`
- **ctor** `log("Couldn't find height data layer with name \"" + this.baseHeight + "\", defaulting to not using a bed.")`
- **ctor** `noScanner()`

