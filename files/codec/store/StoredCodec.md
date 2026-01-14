# codec/store/StoredCodec.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/codec/store/StoredCodec.java`

## Types

### class `StoredCodec`

```java
public class StoredCodec implements Codec<T> /* */
```

#### Fields

- `Codec<T> codec`
- `Codec<T> codec`
- `Codec<T> codec`
- `Codec<T> codec`
- `CodecKey<T> key`  
  _final_

#### Methods / Constructors

- **method** `T decode(BsonValue bsonValue, @Nonnull ExtraInfo extraInfo)`  
  _public_
- **ctor** `decode(bsonValue, extraInfo)`
- **method** `T decodeJson(@Nonnull RawJsonReader reader, ExtraInfo extraInfo)`  
  _public_
- **ctor** `decodeJson(reader, extraInfo)`
- **method** `BsonValue encode(T t, @Nonnull ExtraInfo extraInfo)`  
  _public_
- **ctor** `encode(t, extraInfo)`
- **ctor** `getCodec(this.key)`
- **ctor** `getCodec(this.key)`
- **ctor** `getCodec(this.key)`
- **ctor** `getCodec(this.key)`
- **method** `public StoredCodec(CodecKey<T> key)`
- **method** `Schema toSchema(@Nonnull SchemaContext context)`  
  _public_

