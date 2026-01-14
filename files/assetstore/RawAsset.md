# assetstore/RawAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/assetstore/RawAsset.java`

## Types

### class `RawAsset`

```java
public class RawAsset implements AssetHolder<K> /* */
```

#### Fields

- `char[] buffer`  
  _final_
- `ContainedAssetCodec.Mode containedAssetMode`  
  _final_
- `AssetExtraInfo.Data containerData`  
  _final_
- `boolean inheritTags`
- `K key`  
  _final_
- `int lineOffset`  
  _final_
- `K parentKey`  
  _final_
- `boolean parentKeyResolved`  
  _final_
- `Path parentPath`  
  _final_
- `Path path`  
  _final_

#### Methods / Constructors

- **ctor** `fromBuffer(this.buffer)`
- **method** `char[] getBuffer()`  
  _public_
- **method** `ContainedAssetCodec.Mode getContainedAssetMode()`  
  _public_
- **method** `K getKey()`  
  _public_
- **method** `int getLineOffset()`  
  _public_
- **method** `K getParentKey()`  
  _public_
- **method** `Path getParentPath()`  
  _public_
- **method** `Path getPath()`  
  _public_
- **method** `boolean isParentKeyResolved()`  
  _public_
- **method** `AssetExtraInfo.Data makeData(Class<? extends JsonAssetWithMap<K, ?>> aClass, K key, K parentKey)`  
  _public_
- **method** `new MatchException(null, null)`
- **method** `public RawAsset(K key, Path path)`
- **method** `public RawAsset(Path parentPath, K key, K parentKey, int lineOffset, char[] buffer, AssetExtraInfo.Data containerData, @Nonnull ContainedAssetCodec.Mode containedAssetMode)`
- **method** `private RawAsset(K key, boolean parentKeyResolved, K parentKey, Path path, char[] buffer, AssetExtraInfo.Data containerData, @Nonnull ContainedAssetCodec.Mode containedAssetMode)`
- **method** `new RawAsset(key, true, parentKey, this.path, this.buffer, this.containerData, this.containedAssetMode)`
- **ctor** `switch(this.containedAssetMode)`
- **method** `RawJsonReader toRawJsonReader(@Nonnull Supplier<char[]> bufferSupplier)`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `RawAsset<K> withResolveKeys(K key, K parentKey)`  
  _public_

