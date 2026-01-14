# codec/function/BsonFunctionCodec.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/codec/function/BsonFunctionCodec.java`

## Types

### class `BsonFunctionCodec`

```java
public class BsonFunctionCodec implements Codec<T>, WrappedCodec<T> /* */
```

#### Fields

- `Codec<T> codec`  
  _final_
- `T> decode`
- `BsonValue> encode`

#### Methods / Constructors

- **method** `public BsonFunctionCodec(Codec<T> codec, BiFunction<T, BsonValue, T> decode, BiFunction<BsonValue, T, BsonValue> encode)`
- **method** `T decode(BsonValue bsonValue, ExtraInfo extraInfo)`  
  _public_
- **method** `BsonValue encode(T r, ExtraInfo extraInfo)`  
  _public_
- **method** `Codec<T> getChildCodec()`  
  _public_
- **ctor** `requireNonNull(codec, "codec parameter can't be null")`
- **ctor** `requireNonNull(decode, "decode parameter can't be null")`
- **ctor** `requireNonNull(encode, "encode parameter can't be null")`
- **method** `Schema toSchema(@Nonnull SchemaContext context)`  
  _public_
- **ctor** `toSchema(context)`

