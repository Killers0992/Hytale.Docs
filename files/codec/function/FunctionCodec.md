# codec/function/FunctionCodec.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/codec/function/FunctionCodec.java`

## Types

### class `FunctionCodec`

```java
public class FunctionCodec implements Codec<R> /* */
```

#### Fields

- `Codec<T> codec`  
  _final_
- `R> decode`
- `T decode`
- `T decode`
- `T> encode`
- `R value`
- `return value`
- `R value`
- `return value`

#### Methods / Constructors

- **ctor** `apply(decode)`
- **ctor** `apply(decode)`
- **method** `R decode(BsonValue bsonValue, ExtraInfo extraInfo)`  
  _public_
- **ctor** `decode(bsonValue, extraInfo)`
- **method** `R decodeJson(@Nonnull RawJsonReader reader, ExtraInfo extraInfo)`  
  _public_
- **ctor** `decodeJson(reader, extraInfo)`
- **method** `BsonValue encode(R r, ExtraInfo extraInfo)`  
  _public_
- **method** `public FunctionCodec(Codec<T> codec, Function<T, R> decode, Function<R, T> encode)`
- **ctor** `requireNonNull(codec, "codec parameter can't be null")`
- **ctor** `requireNonNull(decode, "decode parameter can't be null")`
- **ctor** `requireNonNull(encode, "encode parameter can't be null")`
- **method** `Schema toSchema(@Nonnull SchemaContext context)`  
  _public_
- **ctor** `toSchema(context)`

