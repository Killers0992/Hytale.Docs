# codec/schema/config/ArraySchema.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/codec/schema/config/ArraySchema.java`

## Types

### class `ArraySchema`

```java
public class ArraySchema extends Schema /* */
```

#### Fields

- `ArrayCodec<Schema> array`  
  _private_
- `BuilderCodec<ArraySchema> CODEC`  
  _final_
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `Object items`  
  _private_
- `Integer maxItems`  
  _private_
- `Integer minItems`  
  _private_
- `int result`
- `return result`
- `ArraySchema that`
- `return true`
- `Boolean uniqueItems`  
  _private_

#### Methods / Constructors

- **method** `public ArraySchema()`
- **method** `public ArraySchema(Schema item)`
- **ctor** `booleanValue()`
- **ctor** `build()`
- **method** `Object decode(@Nonnull BsonValue bsonValue, @Nonnull ExtraInfo extraInfo)`  
  _public_
- **ctor** `decode(bsonValue, extraInfo)`
- **ctor** `decode(bsonValue, extraInfo)`
- **method** `BsonValue encode(Object o, ExtraInfo extraInfo)`  
  _public_
- **ctor** `encode(o, extraInfo)`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `Object getItems()`  
  _public_
- **method** `Integer getMaxItems()`  
  _public_
- **method** `Integer getMinItems()`  
  _public_
- **method** `boolean getUniqueItems()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode()`
- **ctor** `if(o instanceof Schema[])`
- **method** `private ItemOrItems()`
- **ctor** `setItem(item)`
- **method** `void setItem(Schema items)`  
  _public_
- **method** `void setItems(Schema... items)`  
  _public_
- **method** `void setMaxItems(Integer maxItems)`  
  _public_
- **method** `void setMinItems(Integer minItems)`  
  _public_
- **method** `void setUniqueItems(boolean uniqueItems)`  
  _public_
- **method** `Schema toSchema(@Nonnull SchemaContext context)`  
  _public_
- **ctor** `valueOf(uniqueItems)`

### class `ItemOrItems`

```java
static class ItemOrItems implements Codec<Object>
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

