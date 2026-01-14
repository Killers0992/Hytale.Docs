# codec/KeyedCodec.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/codec/KeyedCodec.java`

## Types

### class `KeyedCodec`

```java
public class KeyedCodec
```

#### Fields

- `BsonValue bsonValue`
- `BsonValue bsonValue`
- `BsonValue bsonValue`
- `Codec<T> codec`  
  _final_
- `return def`
- `return def`
- `char firstCharFromKey`
- `char firstCharFromKey`
- `String key`  
  _final_
- `return null`
- `return null`
- `boolean required`  
  _final_

#### Methods / Constructors

- **ctor** `catch(Exception e)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(Exception e)`
- **ctor** `charAt(0)`
- **ctor** `charAt(0)`
- **method** `new CodecException("Failed decode", document, extraInfo, e)`
- **method** `new CodecException("Failed decode", document, extraInfo, e)`
- **method** `new CodecException("Failed decode", document, extraInfo, e)`
- **method** `new CodecException("Failed encode", t, extraInfo, e)`
- **method** `new CodecException("Failed to decode", bsonValue, extraInfo, e)`
- **method** `new CodecException("Failed to decode", bsonValue, extraInfo, e)`
- **ctor** `decode(bsonValue, extraInfo)`
- **method** `T decode(BsonValue bsonValue, @Nonnull ExtraInfo extraInfo)`  
  _protected_
- **ctor** `decode(bsonValue, extraInfo)`
- **ctor** `decode(bsonValue, extraInfo)`
- **method** `T decodeAndInherit(@Nullable BsonValue bsonValue, T parent, @Nonnull ExtraInfo extraInfo)`  
  _protected_
- **ctor** `empty()`
- **ctor** `empty()`
- **method** `BsonValue encode(T t, ExtraInfo extraInfo)`  
  _protected_
- **ctor** `encode(t, extraInfo)`
- **method** `Optional<T> get(BsonDocument document)`  
  _public_
- **method** `return get(document, EmptyExtraInfo.EMPTY)`
- **method** `Optional<T> get(@Nullable BsonDocument document, @Nonnull ExtraInfo extraInfo)`  
  _public_
- **ctor** `get(this.key)`
- **ctor** `get(this.key)`
- **ctor** `get(this.key)`
- **method** `Optional<T> getAndInherit(@Nullable BsonDocument document, T parent, @Nonnull ExtraInfo extraInfo)`  
  _public_
- **method** `Codec<T> getChildCodec()`  
  _public_
- **method** `String getKey()`  
  _public_
- **method** `T getNow(BsonDocument document)`  
  _public_
- **method** `return getNow(document, EmptyExtraInfo.EMPTY)`
- **method** `T getNow(BsonDocument document, @Nonnull ExtraInfo extraInfo)`  
  _public_
- **method** `T getOrDefault(@Nullable BsonDocument document, @Nonnull ExtraInfo extraInfo, T def)`  
  _public_
- **method** `T getOrNull(BsonDocument document)`  
  _public_
- **method** `return getOrNull(document, EmptyExtraInfo.EMPTY)`
- **method** `T getOrNull(BsonDocument document, @Nonnull ExtraInfo extraInfo)`  
  _public_
- **ctor** `if(t != null)`
- **method** `new IllegalArgumentException("Key must not be empty! Key: '" + key + "'")`
- **method** `new IllegalArgumentException("Key must start with an upper case character! Key: '" + key + "'")`
- **method** `new IllegalArgumentException("Key must not be empty! Key: '" + key + "'")`
- **method** `new IllegalArgumentException("Key must start with an upper case character! Key: '" + key + "'")`
- **method** `boolean isRequired()`  
  _public_
- **method** `public KeyedCodec(@Nonnull String key, Codec<T> codec)`
- **method** `public KeyedCodec(@Nonnull String key, Codec<T> codec, boolean required)`
- **method** `public KeyedCodec(@Nonnull String key, Codec<T> codec, boolean required, boolean bypassCaseCheck)`
- **ctor** `orElse(null)`
- **ctor** `popKey()`
- **ctor** `popKey()`
- **ctor** `popKey()`
- **ctor** `pushKey(this.key)`
- **ctor** `pushKey(this.key)`
- **ctor** `pushKey(this.key)`
- **method** `void put(@Nonnull BsonDocument document, T t)`  
  _public_
- **ctor** `put(document, t, EmptyExtraInfo.EMPTY)`
- **method** `void put(@Nonnull BsonDocument document, @Nullable T t, @Nonnull ExtraInfo extraInfo)`  
  _public_
- **ctor** `requireNonNull(key, "key parameter can't be null")`
- **ctor** `requireNonNull(codec, "codec parameter can't be null")`
- **ctor** `requireNonNull(key, "key parameter can't be null")`
- **ctor** `requireNonNull(codec, "codec parameter can't be null")`
- **ctor** `this(key, codec, false)`
- **method** `String toString()`  
  _public_

