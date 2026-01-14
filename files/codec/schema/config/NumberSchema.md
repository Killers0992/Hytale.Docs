# codec/schema/config/NumberSchema.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/codec/schema/config/NumberSchema.java`

## Types

### class `NumberSchema`

```java
public class NumberSchema extends Schema /* */
```

#### Fields

- `BuilderCodec<NumberSchema> CODEC`  
  _final_
- `Double const_`  
  _private_
- `Double default_`  
  _private_
- `double[] enum_`  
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
- `DoubleOrSchema INSTANCE`  
  _final_
- `Object maximum`  
  _private_
- `Object minimum`  
  _private_
- `int result`
- `return result`
- `NumberSchema s`
- `return s`
- `NumberSchema that`
- `return true`

#### Methods / Constructors

- **ctor** `build()`
- **method** `Schema constant(double c)`  
  _static_
- **method** `Object decode(@Nonnull BsonValue bsonValue, ExtraInfo extraInfo)`  
  _public_
- **ctor** `decode(bsonValue, extraInfo)`
- **ctor** `decode(bsonValue, extraInfo)`
- **method** `new DoubleOrSchema()`
- **method** `BsonValue encode(Object o, ExtraInfo extraInfo)`  
  _public_
- **ctor** `encode(o, extraInfo)`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `Double getConst()`  
  _public_
- **method** `Double getDefault()`  
  _public_
- **method** `double[] getEnum()`  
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
- **ctor** `if(o instanceof Double)`
- **method** `new NumberSchema()`
- **method** `void setConst(Double const_)`  
  _public_
- **method** `void setDefault(Double default_)`  
  _public_
- **method** `void setEnum(double[] enum_)`  
  _public_
- **method** `void setExclusiveMaximum(double exclusiveMaximum)`  
  _public_
- **method** `void setExclusiveMaximum(Schema exclusiveMaximum)`  
  _public_
- **method** `void setExclusiveMinimum(double exclusiveMinimum)`  
  _public_
- **method** `void setExclusiveMinimum(Schema exclusiveMinimum)`  
  _public_
- **method** `void setMaximum(double maximum)`  
  _public_
- **method** `void setMaximum(Schema maximum)`  
  _public_
- **method** `void setMinimum(double minimum)`  
  _public_
- **method** `void setMinimum(Schema minimum)`  
  _public_
- **method** `Schema toSchema(@Nonnull SchemaContext context)`  
  _public_
- **ctor** `valueOf(minimum)`
- **ctor** `valueOf(exclusiveMinimum)`
- **ctor** `valueOf(maximum)`
- **ctor** `valueOf(exclusiveMaximum)`

### class `DoubleOrSchema`

```java
static class DoubleOrSchema implements Codec<Object>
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

