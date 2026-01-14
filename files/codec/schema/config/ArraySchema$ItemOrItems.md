# codec/schema/config/ArraySchema$ItemOrItems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/codec/schema/config/ArraySchema$ItemOrItems.java`

## Types

### class `ItemOrItems`

```java
class ItemOrItems implements Codec<Object> /* */
```

#### Fields

- `ArrayCodec<Schema> array`  
  _private_

#### Methods / Constructors

- **method** `Object decode(@Nonnull BsonValue bsonValue, @Nonnull ExtraInfo extraInfo)`  
  _public_
- **ctor** `decode(bsonValue, extraInfo)`
- **ctor** `decode(bsonValue, extraInfo)`
- **method** `BsonValue encode(Object o, ExtraInfo extraInfo)`  
  _public_
- **ctor** `encode(o, extraInfo)`
- **ctor** `if(o instanceof Schema[])`
- **method** `private ItemOrItems()`
- **method** `Schema toSchema(@Nonnull SchemaContext context)`  
  _public_

