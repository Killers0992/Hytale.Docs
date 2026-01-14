# protocol/ParamValue.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/ParamValue.java`

## Types

### class `ParamValue`

```java
abstract class ParamValue
```

#### Fields

- `int MAX_SIZE`  
  _final_
- `ParamValue paramValue`
- `int startPos`
- `StringParamValue sub`
- `BoolParamValue sub`
- `DoubleParamValue sub`
- `IntParamValue sub`
- `LongParamValue sub`
- `int typeId`
- `int typeId`
- `int typeIdLen`
- `int typeIdLen`

#### Methods / Constructors

- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _abstract_
- **ctor** `computeSize()`
- **method** `int computeSizeWithTypeId()`  
  _public_
- **method** `ParamValue deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `error("Unknown polymorphic type ID " + typeId + " for ParamValue")`
- **method** `int getTypeId()`  
  _public_
- **ctor** `if(paramValue instanceof StringParamValue)`
- **ctor** `if(paramValue instanceof BoolParamValue)`
- **ctor** `if(paramValue instanceof DoubleParamValue)`
- **ctor** `if(paramValue instanceof IntParamValue)`
- **ctor** `if(paramValue instanceof LongParamValue)`
- **ctor** `length(buf, offset)`
- **ctor** `length(buffer, offset)`
- **ctor** `peek(buf, offset)`
- **ctor** `peek(buffer, offset)`
- **method** `int serialize(@Nonnull ByteBuf paramByteBuf)`  
  _abstract_
- **ctor** `serialize(buf)`
- **method** `int serializeWithTypeId(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `switch(typeId)`
- **ctor** `switch(typeId)`
- **ctor** `unknownPolymorphicType("ParamValue", typeId)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writerIndex()`

