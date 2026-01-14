# codec/schema/config/IntegerSchema.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/codec/schema/config/IntegerSchema.java`

## Types

### class `IntegerSchema`

```java
public class IntegerSchema extends Schema /* */
```

#### Fields

- `BuilderCodec<IntegerSchema> CODEC`  
  _final_
- `Integer const_`  
  _private_
- `Integer default_`  
  _private_
- `int[] enum_`  
  _private_
- `Object exclusiveMaximum`  
  _private_
- `Object exclusiveMinimum`  
  _private_
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `IntegerOrSchema INSTANCE`  
  _final_
- `Object maximum`  
  _private_
- `Object minimum`  
  _private_
- `int result`
- `return result`
- `IntegerSchema s`
- `return s`
- `IntegerSchema that`
- `return true`

#### Methods / Constructors

- **ctor** `build()`
- **method** `Schema constant(int c)`  
  _static_
- **method** `Object decode(@Nonnull BsonValue bsonValue, ExtraInfo extraInfo)`  
  _public_
- **ctor** `decode(bsonValue, extraInfo)`
- **ctor** `decode(bsonValue, extraInfo)`
- **method** `BsonValue encode(Object o, ExtraInfo extraInfo)`  
  _public_
- **ctor** `encode(o, extraInfo)`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `Integer getConst()`  
  _public_
- **method** `Integer getDefault()`  
  _public_
- **method** `int[] getEnum()`  
  _public_
- **method** `Object getExclusiveMaximum()`  
  _public_
- **method** `Object getExclusiveMinimum()`  
  _public_
- **method** `Object getMaximum()`  
  _public_
- **method** `Object getMinimum()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode()`
- **ctor** `hashCode(this.enum_)`
- **ctor** `if(o instanceof Integer)`
- **method** `new IntegerOrSchema()`
- **method** `new IntegerSchema()`
- **method** `void setConst(Integer const_)`  
  _public_
- **method** `void setDefault(Integer default_)`  
  _public_
- **method** `void setEnum(int[] enum_)`  
  _public_
- **method** `void setExclusiveMaximum(int exclusiveMaximum)`  
  _public_
- **method** `void setExclusiveMaximum(Schema exclusiveMaximum)`  
  _public_
- **method** `void setExclusiveMinimum(int exclusiveMinimum)`  
  _public_
- **method** `void setExclusiveMinimum(Schema exclusiveMinimum)`  
  _public_
- **method** `void setMaximum(int maximum)`  
  _public_
- **method** `void setMaximum(Schema maximum)`  
  _public_
- **method** `void setMinimum(int minimum)`  
  _public_
- **method** `void setMinimum(Schema minimum)`  
  _public_
- **method** `Schema toSchema(@Nonnull SchemaContext context)`  
  _public_
- **ctor** `valueOf(minimum)`
- **ctor** `valueOf(exclusiveMinimum)`
- **ctor** `valueOf(maximum)`
- **ctor** `valueOf(exclusiveMaximum)`

### class `IntegerOrSchema`

```java
static class IntegerOrSchema implements Codec<Object>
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

