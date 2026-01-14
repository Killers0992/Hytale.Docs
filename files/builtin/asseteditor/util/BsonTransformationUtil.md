# builtin/asseteditor/util/BsonTransformationUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/asseteditor/util/BsonTransformationUtil.java`

## Types

### class `BsonTransformationUtil`

```java
public class BsonTransformationUtil
```

#### Fields

- `BsonArray bsonArray`
- `BsonArray bsonArray`
- `BsonDocument bsonDocument`
- `BsonDocument bsonDocument1`
- `int i`
- `int index`
- `BsonValue jsonElement`
- `BsonValue jsonElement`

#### Methods / Constructors

- **ctor** `accept(bsonDocument, propertyPath[propertyPath.length - 1])`
- **method** `void actionOnProperty(BsonDocument entity, @Nonnull String[] propertyPath, @Nonnull BiConsumer<BsonValue, String> biConsumer, boolean create)`  
  _static_
- **method** `new BsonArray()`
- **method** `new BsonArray()`
- **method** `new BsonDocument()`
- **method** `new BsonDocument()`
- **ctor** `for(int i = 0; i < propertyPath.length - 1; i++)`
- **ctor** `get(propertyPath[i])`
- **ctor** `get(index)`
- **ctor** `if(bsonDocument instanceof BsonDocument)`
- **ctor** `if(jsonElement == null || jsonElement instanceof org.bson.BsonNull)`
- **ctor** `if(create)`
- **ctor** `if(jsonElement == null || jsonElement instanceof org.bson.BsonNull)`
- **ctor** `if(create)`
- **ctor** `if(parent instanceof BsonDocument)`
- **ctor** `if(parent instanceof BsonDocument)`
- **ctor** `if(parent instanceof BsonDocument)`
- **method** `void insertProperty(BsonDocument entity, @Nonnull String[] pathElements, BsonValue value)`  
  _static_
- **ctor** `parseInt(propertyPath[i])`
- **ctor** `put(key, value)`
- **ctor** `put(key, value)`
- **ctor** `remove(key)`
- **method** `void removeProperty(BsonDocument entity, @Nonnull String[] propertyPath)`  
  _static_
- **method** `void setProperty(BsonDocument entity, @Nonnull String[] pathElements, BsonValue value)`  
  _static_

