# server/core/command/system/arguments/types/WrappedArgumentType.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/arguments/types/WrappedArgumentType.java`

## Types

### class `WrappedArgumentType`

```java
abstract class WrappedArgumentType extends SingleArgumentType<DataType> /* */
```

#### Fields

- `ArgumentType<DataType> wrappedArgumentType`  
  _final_

#### Methods / Constructors

- **method** `DataType get(@Nonnull MultiArgumentContext context)`  
  _public_
- **ctor** `get(this)`
- **method** `String[] getExamples()`  
  _public_
- **ctor** `getExamples()`
- **ctor** `super(name, argumentUsage, examples)`
- **method** `public WrappedArgumentType(Message name, ArgumentType<DataType> wrappedArgumentType, @Nonnull String argumentUsage, @Nullable String... examples)`

