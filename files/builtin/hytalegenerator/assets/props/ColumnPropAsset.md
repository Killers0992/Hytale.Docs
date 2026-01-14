# builtin/hytalegenerator/assets/props/ColumnPropAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/props/ColumnPropAsset.java`

## Types

### class `ColumnPropAsset`

```java
public class ColumnPropAsset extends PropAsset /* */
```

#### Fields

- `BlockMask blockMask`
- `BlockMaskAsset blockMaskAsset`  
  _private_
- `ArrayList<Integer> blockPositions`
- `ArrayList<Material> blockTypes`
- `BuilderCodec<ColumnPropAsset> CODEC`  
  _final_
- `ColumnBlock> CODEC`
- `ColumnBlock[] columnBlocks`  
  _private_
- `AssetExtraInfo.Data data`  
  _private_
- `Directionality directionality`
- `DirectionalityAsset directionalityAsset`  
  _private_
- `int i`
- `String id`  
  _private_
- `MaterialAsset materialAsset`  
  _private_
- `Scanner scanner`
- `ScannerAsset scannerAsset`  
  _private_
- `int y`  
  _private_

#### Methods / Constructors

- **method** `new BlockMask()`
- **method** `new BlockMaskAsset()`
- **ctor** `build()`
- **method** `Prop build(@Nonnull PropAsset.Argument argument)`  
  _public_
- **ctor** `build(argument.materialCache)`
- **ctor** `build()`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **ctor** `cleanUp()`
- **ctor** `cleanUp()`
- **method** `new ColumnProp(blockPositions, blockTypes, blockMask, scanner, directionality, argument.materialCache)`
- **ctor** `for(int i = 0; i < this.columnBlocks.length; i++)`
- **method** `String getId()`  
  _public_
- **ctor** `if(this.directionalityAsset == null)`
- **ctor** `if(this.blockMaskAsset != null)`
- **method** `new MaterialAsset("Empty", "Empty")`
- **ctor** `noProp()`
- **ctor** `noProp()`
- **method** `new OriginScannerAsset()`
- **method** `new StaticDirectionalityAsset()`

### class `ColumnBlock`

```java
static class ColumnBlock implements JsonAssetWithMap<String, DefaultAssetMap<String, ColumnBlock>> /* */
```

#### Fields

- `ColumnBlock> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `String id`  
  _private_
- `MaterialAsset materialAsset`  
  _private_
- `int y`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `String getId()`  
  _public_
- **method** `new MaterialAsset("Empty", "Empty")`

