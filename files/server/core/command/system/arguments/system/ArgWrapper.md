# server/core/command/system/arguments/system/ArgWrapper.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/arguments/system/ArgWrapper.java`

## Types

### class `ArgWrapper`

```java
final class ArgWrapper extends WrappedArg<BasicType>, BasicType>
```

#### Fields

- `ArgumentType<BasicType> argumentType`  
  _final_
- `W> wrappedArgProviderFunction`

#### Methods / Constructors

- **ctor** `apply(argument)`
- **method** `ArgumentType<BasicType> argumentType()`  
  _public_
- **method** `public ArgWrapper(@Nonnull ArgumentType<BasicType> argumentType, @Nonnull Function<Argument<?, BasicType>, W> wrappedArgProviderFunction)`
- **method** `boolean equals(Object o)`  
  _final_
- **method** `int hashCode()`  
  _final_
- **method** `String toString()`  
  _final_
- **method** `W wrapArg(@Nonnull Argument<?, BasicType> argument)`  
  _public_
- **method** `W> wrappedArgProviderFunction()`

