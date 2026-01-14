# server/core/command/system/arguments/system/RequiredArg.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/arguments/system/RequiredArg.java`

## Types

### class `RequiredArg`

```java
public class RequiredArg extends Argument<RequiredArg<DataType>, DataType> /* */
```

#### Fields

- `return this`

#### Methods / Constructors

- **method** `RequiredArg<DataType> getThis()`  
  _protected_
- **method** `Message getUsageMessage()`  
  _public_
- **method** `Message getUsageMessageWithoutDescription()`  
  _public_
- **method** `Message getUsageOneLiner()`  
  _public_
- **method** `new IllegalArgumentException("Cannot create a Required Argument with 0 parameters.")`
- **ctor** `insert(">")`
- **ctor** `insert("\"")`
- **ctor** `insert(">")`
- **method** `public RequiredArg(@Nonnull AbstractCommand commandRegisteredTo, @Nonnull String name, @Nonnull String description, @Nonnull ArgumentType<DataType> argumentType)`
- **ctor** `super(commandRegisteredTo, name, description, argumentType)`

