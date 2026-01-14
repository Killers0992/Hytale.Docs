# protocol/packets/window/WindowAction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/window/WindowAction.java`

## Types

### class `WindowAction`

```java
abstract class WindowAction
```

#### Fields

- `int MAX_SIZE`  
  _final_
- `int startPos`
- `CraftRecipeAction sub`
- `TierUpgradeAction sub`
- `SelectSlotAction sub`
- `ChangeBlockAction sub`
- `SetActiveAction sub`
- `CraftItemAction sub`
- `UpdateCategoryAction sub`
- `CancelCraftingAction sub`
- `SortItemsAction sub`
- `int typeId`
- `int typeId`
- `int typeIdLen`
- `int typeIdLen`
- `WindowAction windowAction`

#### Methods / Constructors

- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _abstract_
- **ctor** `computeSize()`
- **method** `int computeSizeWithTypeId()`  
  _public_
- **method** `WindowAction deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `error("Unknown polymorphic type ID " + typeId + " for WindowAction")`
- **method** `int getTypeId()`  
  _public_
- **ctor** `if(windowAction instanceof CraftRecipeAction)`
- **ctor** `if(windowAction instanceof TierUpgradeAction)`
- **ctor** `if(windowAction instanceof SelectSlotAction)`
- **ctor** `if(windowAction instanceof ChangeBlockAction)`
- **ctor** `if(windowAction instanceof SetActiveAction)`
- **ctor** `if(windowAction instanceof CraftItemAction)`
- **ctor** `if(windowAction instanceof UpdateCategoryAction)`
- **ctor** `if(windowAction instanceof CancelCraftingAction)`
- **ctor** `if(windowAction instanceof SortItemsAction)`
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
- **ctor** `unknownPolymorphicType("WindowAction", typeId)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writerIndex()`

