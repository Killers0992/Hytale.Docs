# assetstore/codec/AssetCodec.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/assetstore/codec/AssetCodec.java`
- **Package:** `com.hypixel.hytale.assetstore.codec`

## Imports

- `com.hypixel.hytale.assetstore.AssetExtraInfo`
- `com.hypixel.hytale.codec.InheritCodec`
- `com.hypixel.hytale.codec.KeyedCodec`
- `com.hypixel.hytale.codec.util.RawJsonReader`
- `com.hypixel.hytale.codec.validation.ValidatableCodec`
- `java.io.IOException`
- `javax.annotation.Nullable`

## Types

### interface `AssetCodec`

```java
public interface AssetCodec extends com.hypixel.hytale.assetstore.JsonAsset<K>>
```

#### Fields

- `throws IOException`
- `throws IOException`

#### Methods / Constructors

- **method** `T decodeAndInheritJsonAsset(RawJsonReader paramRawJsonReader, T paramT, AssetExtraInfo<K> paramAssetExtraInfo)`
- **method** `T decodeJsonAsset(RawJsonReader paramRawJsonReader, AssetExtraInfo<K> paramAssetExtraInfo)`
- **method** `AssetExtraInfo.Data getData(T paramT)`
- **method** `KeyedCodec<K> getKeyCodec()`
- **method** `KeyedCodec<K> getParentCodec()`

