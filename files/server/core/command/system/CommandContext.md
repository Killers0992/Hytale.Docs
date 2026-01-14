# server/core/command/system/CommandContext.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/CommandContext.java`

## Types

### class `CommandContext`

```java
final class CommandContext
```

#### Fields

- `String[]> argInput`
- `Object> argValues`
- `AbstractCommand calledCommand`  
  _final_
- `DataType convertedValue`
- `DefaultArg<?> defaultArg`
- `Object defaultValue`
- `AbstractOptionalArg.DefaultValueArgument<?> defaultValueArgument`
- `String inputString`  
  _final_
- `int numParameters`
- `instanceof Player`
- `CommandSender sender`  
  _final_

#### Methods / Constructors

- **method** `void appendArgumentData(@Nonnull Argument<?, DataType> argument, @Nonnull String[] data, boolean asListArgument, @Nonnull ParseResult parseResult)`
- **ctor** `cast(this.sender)`
- **ctor** `catch(ClassCastException e)`
- **method** `public CommandContext(@Nonnull AbstractCommand calledCommand, @Nonnull CommandSender sender, @Nonnull String inputString)`
- **ctor** `containsKey(argument)`
- **method** `DataType get(@Nonnull Argument<?, DataType> argument)`
- **ctor** `get(argument)`
- **ctor** `get(argument)`
- **method** `AbstractCommand getCalledCommand()`  
  _public_
- **ctor** `getDefaultValue()`
- **method** `String[] getInput(@Nonnull Argument<?, ?> argument)`  
  _public_
- **method** `String getInputString()`  
  _public_
- **ctor** `getNumberOfParameters()`
- **ctor** `getReference()`
- **ctor** `if(data.length == 0 && argument instanceof DefaultArg)`
- **method** `boolean isPlayer()`  
  _public_
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **ctor** `parse(data, parseResult)`
- **method** `boolean provided(@Nonnull Argument<?, ?> argument)`  
  _public_
- **ctor** `put(argument, convertedValue)`
- **ctor** `put(argument, data)`
- **ctor** `put(argument, defaultValue)`
- **method** `CommandSender sender()`  
  _public_
- **method** `T senderAs(@Nonnull Class<T> senderType)`
- **method** `Ref<EntityStore> senderAsPlayerRef()`  
  _public_
- **method** `new SenderTypeException(senderType)`
- **method** `void sendMessage(@Nonnull Message message)`  
  _public_
- **ctor** `sendMessage(message)`
- **ctor** `validate(convertedValue, parseResult)`

