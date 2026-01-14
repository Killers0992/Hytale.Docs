# server/core/command/system/arguments/system/WrappedArg.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/arguments/system/WrappedArg.java`

## Types

### class `WrappedArg`

```java
abstract class WrappedArg
```

#### Fields

- `AbstractOptionalArg abstractOptionalArg`
- `BasicType> arg`
- `BasicType> argument`

#### Methods / Constructors

- **method** `D addAliases(@Nonnull String... aliases)`
- **ctor** `addAliases(aliases)`
- **method** `BasicType get(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **method** `BasicType> getArg()`
- **method** `String getDescription()`  
  _public_
- **ctor** `getDescription()`
- **method** `String getName()`  
  _public_
- **ctor** `getName()`
- **ctor** `if(argument instanceof AbstractOptionalArg)`
- **method** `boolean provided(@Nonnull CommandContext context)`  
  _public_
- **ctor** `provided(context)`
- **method** `new UnsupportedOperationException("You are trying to add aliases to a wrapped arg that is wrapping a RequiredArgument. RequiredArguments do not accept aliases")`
- **method** `public WrappedArg(@Nonnull Argument<?, BasicType> arg)`

