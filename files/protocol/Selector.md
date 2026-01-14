# protocol/Selector.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/Selector.java`

## Types

### class `Selector`

```java
abstract class Selector
```

#### Fields

- `int MAX_SIZE`  
  _final_
- `Selector selector`
- `int startPos`
- `AOECircleSelector sub`
- `AOECylinderSelector sub`
- `RaycastSelector sub`
- `HorizontalSelector sub`
- `StabSelector sub`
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
- **method** `Selector deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `error("Unknown polymorphic type ID " + typeId + " for Selector")`
- **method** `int getTypeId()`  
  _public_
- **ctor** `if(selector instanceof AOECircleSelector)`
- **ctor** `if(selector instanceof AOECylinderSelector)`
- **ctor** `if(selector instanceof RaycastSelector)`
- **ctor** `if(selector instanceof HorizontalSelector)`
- **ctor** `if(selector instanceof StabSelector)`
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
- **ctor** `unknownPolymorphicType("Selector", typeId)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writerIndex()`

