# server/npc/sensorinfo/InfoProviderBase.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/sensorinfo/InfoProviderBase.java`

## Types

### class `InfoProviderBase`

```java
abstract class InfoProviderBase implements InfoProvider /* */
```

#### Fields

- `ExtraInfoProvider> extraProviders`
- `return null`
- `return null`
- `ParameterProvider parameterProvider`  
  _final_
- `ExtraInfoProvider passedExtraInfo`  
  _protected_

#### Methods / Constructors

- **ctor** `for(ExtraInfoProvider provider : providers)`
- **ctor** `get(clazz)`
- **method** `E getExtraInfo(Class<E> clazz)`
- **method** `ParameterProvider getParameterProvider(int parameter)`  
  _public_
- **ctor** `getParameterProvider(parameter)`
- **method** `E getPassedExtraInfo(Class<E> clazz)`
- **method** `public InfoProviderBase()`
- **method** `public InfoProviderBase(ParameterProvider parameterProvider)`
- **method** `public InfoProviderBase(ParameterProvider parameterProvider, @Nonnull ExtraInfoProvider... providers)`
- **method** `void passExtraInfo(E provider)`
- **ctor** `this(null)`

