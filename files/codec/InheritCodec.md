# codec/InheritCodec.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/codec/InheritCodec.java`
- **Package:** `com.hypixel.hytale.codec`

## Imports

- `javax.annotation.Nullable`
- `org.bson.BsonDocument`

## Types

### interface `InheritCodec`

```java
public interface InheritCodec extends Codec<T>, RawJsonInheritCodec<T>
```

#### Methods / Constructors

- **method** `T decodeAndInherit(BsonDocument paramBsonDocument, T paramT, ExtraInfo paramExtraInfo)`
- **method** `void decodeAndInherit(BsonDocument paramBsonDocument, T paramT1, T paramT2, ExtraInfo paramExtraInfo)`

