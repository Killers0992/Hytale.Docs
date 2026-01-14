# codec/schema/config/NumberSchema$DoubleOrSchema.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/codec/schema/config/NumberSchema$DoubleOrSchema.java`

## Types

### class `DoubleOrSchema`

```java
class DoubleOrSchema implements Codec<Object> /* */
```

#### Fields

- `DoubleOrSchema INSTANCE`  
  _final_

#### Methods / Constructors

- **method** `Object decode(@Nonnull BsonValue bsonValue, ExtraInfo extraInfo)`  
  _public_
- **ctor** `decode(bsonValue, extraInfo)`
- **ctor** `decode(bsonValue, extraInfo)`
- **method** `new DoubleOrSchema()`
- **method** `BsonValue encode(Object o, ExtraInfo extraInfo)`  
  _public_
- **ctor** `encode(o, extraInfo)`
- **ctor** `if(o instanceof Double)`
- **method** `Schema toSchema(@Nonnull SchemaContext context)`  
  _public_

