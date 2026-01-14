# server/core/command/system/arguments/system/OptionalArg.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/arguments/system/OptionalArg.java`

## Types

### class `OptionalArg`

```java
public class OptionalArg extends AbstractOptionalArg<OptionalArg<DataType>, DataType> /* */
```

#### Fields

- `return this`

#### Methods / Constructors

- **method** `OptionalArg<DataType> getThis()`  
  _protected_
- **method** `Message getUsageMessage()`  
  _public_
- **method** `Message getUsageOneLiner()`  
  _public_
- **method** `new IllegalArgumentException("Cannot create an Optional Argument with 0 parameters. If you want to have 0 parameters, use Flag Arguments")`
- **ctor** `insert("\"")`
- **ctor** `insert("=?]")`
- **method** `public OptionalArg(@Nonnull AbstractCommand commandRegisteredTo, @Nonnull String name, @Nonnull String description, @Nonnull ArgumentType<DataType> argumentType)`
- **ctor** `super(commandRegisteredTo, name, description, argumentType)`

