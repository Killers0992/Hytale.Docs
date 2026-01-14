# codec/schema/config/IntegerSchema$IntegerOrSchema.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/codec/schema/config/IntegerSchema$IntegerOrSchema.java`

## Types

### class `IntegerOrSchema`

```java
class IntegerOrSchema implements Codec<Object> /* */
```

#### Fields

- `IntegerOrSchema INSTANCE`  
  _final_

#### Methods / Constructors

- **method** `Object decode(@Nonnull BsonValue bsonValue, ExtraInfo extraInfo)`  
  _public_
- **ctor** `decode(bsonValue, extraInfo)`
- **ctor** `decode(bsonValue, extraInfo)`
- **method** `BsonValue encode(Object o, ExtraInfo extraInfo)`  
  _public_
- **ctor** `encode(o, extraInfo)`
- **ctor** `if(o instanceof Integer)`
- **method** `new IntegerOrSchema()`
- **method** `Schema toSchema(@Nonnull SchemaContext context)`  
  _public_

