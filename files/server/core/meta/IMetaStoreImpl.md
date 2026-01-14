# server/core/meta/IMetaStoreImpl.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/meta/IMetaStoreImpl.java`
- **Package:** `com.hypixel.hytale.server.core.meta`

## Imports

- `com.hypixel.hytale.codec.ExtraInfo`
- `java.util.function.BiConsumer`
- `org.bson.BsonDocument`
- `org.bson.BsonValue`

## Types

### interface `IMetaStoreImpl`

```java
public interface IMetaStoreImpl extends IMetaStore<K>
```

#### Methods / Constructors

- **method** `void decode(BsonDocument paramBsonDocument, ExtraInfo paramExtraInfo)`
- **method** `BsonDocument encode(ExtraInfo paramExtraInfo)`
- **method** `void forEachUnknownEntry(BiConsumer<String, BsonValue> paramBiConsumer)`
- **method** `IMetaRegistry<K> getRegistry()`

