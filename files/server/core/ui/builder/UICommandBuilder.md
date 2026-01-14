# server/core/ui/builder/UICommandBuilder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/ui/builder/UICommandBuilder.java`

## Types

### class `UICommandBuilder`

```java
public class UICommandBuilder
```

#### Fields

- `BsonArray arr`
- `BsonArray arr`
- `Codec codec`
- `Codec codec`
- `Codec<T> codec`
- `Codec> CODEC_MAP`
- `List<CustomUICommand> commands`  
  _final_
- `CustomUICommand[] EMPTY_COMMAND_ARRAY`  
  _final_
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `BsonDocument valueWrapper`

#### Methods / Constructors

- **method** `UICommandBuilder append(String documentPath)`  
  _public_
- **method** `UICommandBuilder append(String selector, String documentPath)`  
  _public_
- **method** `UICommandBuilder appendInline(String selector, String document)`  
  _public_
- **method** `new BsonArray()`
- **method** `new BsonArray()`
- **method** `new BsonDocument()`
- **method** `UICommandBuilder clear(String selector)`  
  _public_
- **ctor** `for(T d : data)`
- **method** `CustomUICommand[] getCommands()`  
  _public_
- **ctor** `if(codec == null)`
- **method** `new IllegalArgumentException("Method only accepts references without a direct value")`
- **method** `UICommandBuilder insertBefore(String selector, String documentPath)`  
  _public_
- **method** `UICommandBuilder insertBeforeInline(String selector, String document)`  
  _public_
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new ObjectArrayList()`
- **ctor** `put("0", bsonValue)`
- **ctor** `put(Area.class, Area.CODEC)`
- **ctor** `put(ItemGridSlot.class, ItemGridSlot.CODEC)`
- **ctor** `put(ItemStack.class, ItemStack.CODEC)`
- **ctor** `put(LocalizableString.class, LocalizableString.CODEC)`
- **ctor** `put(PatchStyle.class, PatchStyle.CODEC)`
- **ctor** `put(DropdownEntryInfo.class, DropdownEntryInfo.CODEC)`
- **ctor** `put(Anchor.class, Anchor.CODEC)`
- **method** `UICommandBuilder remove(String selector)`  
  _public_
- **method** `UICommandBuilder set(String selector, @Nonnull Value<T> ref)`
- **method** `UICommandBuilder set(String selector, @Nonnull String str)`  
  _public_
- **method** `UICommandBuilder set(String selector, @Nonnull Message message)`  
  _public_
- **method** `UICommandBuilder set(String selector, boolean b)`  
  _public_
- **method** `UICommandBuilder set(String selector, float n)`  
  _public_
- **method** `UICommandBuilder set(String selector, int n)`  
  _public_
- **method** `UICommandBuilder set(String selector, double n)`  
  _public_
- **method** `UICommandBuilder set(String selector, @Nonnull T[] data)`
- **method** `UICommandBuilder set(String selector, @Nonnull List<T> data)`
- **method** `UICommandBuilder setBsonValue(String selector, BsonValue bsonValue)`  
  _private_
- **method** `UICommandBuilder setNull(String selector)`  
  _public_
- **method** `UICommandBuilder setObject(String selector, @Nonnull Object data)`  
  _public_
- **ctor** `toArray(x$0 -> new CustomUICommand[x$0])`

