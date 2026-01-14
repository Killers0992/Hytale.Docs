# protocol/packets/window/SortItemsAction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/window/SortItemsAction.java`

## Types

### class `SortItemsAction`

```java
public class SortItemsAction extends WindowAction /* */
```

#### Fields

- `SortItemsAction copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `SortItemsAction obj`
- `return obj`
- `SortItemsAction other`
- `SortType sortType`  
  _public_
- `int startPos`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `SortItemsAction clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SortItemsAction deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.sortType, other.sortType)`
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `hash(new Object[] { this.sortType })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof SortItemsAction)`
- **method** `int serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public SortItemsAction(@Nonnull SortType sortType)`
- **method** `public SortItemsAction(@Nonnull SortItemsAction other)`
- **method** `new SortItemsAction()`
- **method** `new SortItemsAction()`
- **method** `public SortItemsAction()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writerIndex()`

