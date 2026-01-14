# server/core/command/system/arguments/types/MultiArgumentType.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/arguments/types/MultiArgumentType.java`

## Types

### class `MultiArgumentType`

```java
abstract class MultiArgumentType extends ArgumentType<DataType> /* */
```

#### Fields

- `SingleArgumentType<?>> argumentValues`
- `int endOfLastIndex`
- `MultiArgumentContext multiArgumentContext`
- `return null`
- `WrappedArgumentType<D> wrappedArgumentType`
- `return wrappedArgumentType`

#### Methods / Constructors

- **method** `new IllegalArgumentException("Cannot register two MultiArgumentType parameters with the same name")`
- **method** `new MultiArgumentContext()`
- **method** `public MultiArgumentType(@Nonnull String name, @Nonnull String argumentUsage, @Nullable String... examples)`
- **method** `new Object2ObjectLinkedOpenHashMap()`
- **method** `DataType parse(@Nonnull String[] input, @Nonnull ParseResult parseResult)`  
  _public_
- **method** `return parse(multiArgumentContext, parseResult)`
- **method** `DataType parse(@Nonnull MultiArgumentContext paramMultiArgumentContext, @Nonnull ParseResult paramParseResult)`  
  _abstract_
- **ctor** `put(name, wrappedArgumentType)`
- **ctor** `size()`
- **ctor** `super(name, argumentUsage, 0, examples)`
- **ctor** `toLowerCase()`
- **ctor** `withOverriddenUsage(usage)`
- **method** `WrappedArgumentType<D> withParameter(@Nonnull String name, @Nonnull String usage, @Nonnull SingleArgumentType<D> argumentType)`

