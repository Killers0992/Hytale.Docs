# server/core/command/system/arguments/system/DefaultArg.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/arguments/system/DefaultArg.java`

## Types

### class `DefaultArg`

```java
public class DefaultArg extends AbstractOptionalArg<DefaultArg<DataType>, DataType> /* */ implements AbstractOptionalArg.DefaultValueArgument<DataType> /* */ implements AbstractOptionalArg.DefaultValueArgument<DataType> /* */
```

#### Fields

- `DataType defaultValue`  
  _final_
- `String defaultValueDescription`  
  _final_
- `String defaultValueStr`
- `return this`

#### Methods / Constructors

- **method** `public DefaultArg(@Nonnull AbstractCommand commandRegisteredTo, @Nonnull String name, @Nonnull String description, @Nonnull ArgumentType<DataType> argumentType, @Nonnull DataType defaultValue, @Nonnull String defaultValueDescription)`
- **method** `DataType getDefaultValue()`  
  _final_
- **method** `String getDefaultValueDescription()`  
  _public_
- **method** `DefaultArg<DataType> getThis()`  
  _protected_
- **method** `Message getUsageMessage()`  
  _public_
- **method** `Message getUsageOneLiner()`  
  _public_
- **ctor** `insert("\"")`
- **ctor** `insert("]")`
- **ctor** `super(commandRegisteredTo, name, description, argumentType)`
- **ctor** `toString()`
- **method** `void validateDefaultValue(@Nonnull ParseResult parseResult)`  
  _public_

