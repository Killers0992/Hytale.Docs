# server/npc/sensorinfo/ValueWrappedInfoProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/sensorinfo/ValueWrappedInfoProvider.java`

## Types

### class `ValueWrappedInfoProvider`

```java
public class ValueWrappedInfoProvider implements InfoProvider /* */
```

#### Fields

- `ParameterProvider parameterProvider`  
  _final_
- `ParameterProvider provider`
- `return provider`
- `InfoProvider wrappedProvider`  
  _final_

#### Methods / Constructors

- **method** `E getExtraInfo(Class<E> clazz)`
- **method** `ParameterProvider getParameterProvider(int parameter)`  
  _public_
- **ctor** `getParameterProvider(parameter)`
- **method** `E getPassedExtraInfo(Class<E> clazz)`
- **method** `IPositionProvider getPositionProvider()`  
  _public_
- **method** `boolean hasPosition()`  
  _public_
- **method** `void passExtraInfo(E provider)`
- **ctor** `passExtraInfo(provider)`
- **method** `public ValueWrappedInfoProvider(@Nullable InfoProvider wrappedProvider, @Nonnull ParameterProvider parameterProvider)`

